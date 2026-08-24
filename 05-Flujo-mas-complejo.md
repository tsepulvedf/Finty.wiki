# 5. Flujo más complejo — Registrar una transacción

`POST /api/v1/transactions/` es el recorrido más complejo del sistema. No por la cantidad de código, sino porque es el único punto donde **convergen todas las decisiones arquitectónicas del proyecto**:

| Elemento | Cómo participa |
|----------|----------------|
| Las cuatro capas | HTTP → servicios → dominio → persistencia, y de vuelta |
| Los tres patrones | Factory elige el clasificador, Builder construye, Service Layer orquesta |
| Seis invariantes | INV-01, INV-03, INV-04, INV-07, INV-08, INV-09, INV-11, INV-12, INV-14 |
| Un colaborador externo | El categorizador, que puede fallar |
| Concurrencia | Dos peticiones simultáneas sobre la misma cuenta |
| Atomicidad | Escribe en dos tablas y debe revertir ambas o ninguna |

Cualquier otro endpoint es un subconjunto de este.

---

## Diagrama de secuencia

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant V as TransactionsAPIView
    participant SER as TransactionInputSerializer
    participant F as CategorizerFactory
    participant TS as TransactionService
    participant AS as AccountService
    participant B as TransactionBuilder
    participant CAT as Categorizer
    participant BC as BalanceCalculator
    participant DB as PostgreSQL

    C->>V: POST /api/v1/transactions/<br/>{account_id, amount, type, occurred_on, description}

    Note over V: INV-01 · IsAuthenticated global

    V->>SER: is_valid(raise_exception=True)
    SER-->>V: validated_data
    Note over SER: Solo sintaxis: tipos, formato,<br/>conjunto de valores. Decimal, no float.

    V->>F: get_categorizer()
    F-->>V: Categorizer, segun CATEGORIZER_PROVIDER
    V->>TS: TransactionService(categorizer)
    Note over V,TS: Punto exacto de la inversion<br/>de dependencias

    V->>TS: register_transaction(user, **datos)

    rect rgb(232, 240, 246)
        Note over TS,DB: db_transaction.atomic()

        TS->>AS: get_locked_account(user, account_id)
        AS->>DB: SELECT … WHERE id=? AND user_id=? FOR UPDATE
        DB-->>AS: fila bloqueada
        AS-->>TS: Account
        Note over AS: INV-03 y el bloqueo,<br/>en un solo WHERE

        TS->>AS: build_snapshot(account)
        AS-->>TS: AccountSnapshot
        Note over AS: Unico punto donde una fila<br/>se convierte en dominio

        TS->>B: for_account(snapshot).with_amount()<br/>.of_type().occurred_on()…
        TS->>B: build()

        B->>B: INV-04, INV-09, INV-11, INV-12,<br/>cuenta no archivada

        B->>CAT: categorize(description, amount, type)
        alt Clasificacion exitosa
            CAT-->>B: CategorySuggestion(source=ai|rule|mock)
        else El mecanismo falla
            Note over CAT: Resuelve internamente.<br/>Nunca propaga.
            CAT-->>B: CategorySuggestion(source=rule, confianza reducida)
        end

        B->>B: ensure_categorized() · INV-08
        B-->>TS: TransactionDraft

        TS->>BC: apply(snapshot.balance, monto, tipo)
        BC-->>TS: nuevo Money
        TS->>TS: ensure_balance_allowed() · INV-14

        TS->>DB: SELECT Category WHERE name=?
        DB-->>TS: Category
        TS->>TS: applies_to coincide con el tipo

        TS->>DB: INSERT Transaction (draft → fila)
        TS->>DB: UPDATE Account SET balance, updated_at
        Note over TS,DB: INV-07 · balance = apertura + Σ
    end

    TS-->>V: Transaction

    alt Todo correcto
        V-->>C: 201 Created + TransactionOutputSerializer
    else DomainError
        Note over V: Sin try/except.<br/>El manejador global traduce.
        V-->>C: 404 · 409 · 422 segun la superclase
    end
```

---

## Recorrido paso a paso

### 1 · La petición llega autenticada

`IsAuthenticated` está configurado como permiso global, no endpoint por endpoint. **INV-01 se cumple por omisión**: abrir un endpoint público exige escribirlo explícitamente. En una aplicación financiera, olvidar proteger algo debe ser difícil, no fácil.

### 2 · El serializer valida sintaxis, no semántica

Comprueba que `amount` sea un decimal de dos cifras, que `type` esté dentro del conjunto de valores, que `occurred_on` sea una fecha. Nada más.

Que la cuenta sea del usuario, que la categoría exista o que el balance quede negativo son **decisiones del servicio**. El serializer no consulta la base de datos: hay un test de arquitectura que verifica que ninguna llamada `.objects.` aparece en el módulo.

`DecimalField` entrega un `Decimal`, nunca un `float`. Es lo que permite que el dinero llegue intacto al dominio.

### 3–4 · La vista pide un clasificador y arma el servicio

```python
def build_service(self):
    return TransactionService(CategorizerFactory.get_categorizer())
```

Estas dos líneas son **el punto exacto donde se cierra la inversión de dependencias**. La vista es la única que conoce la fábrica; el servicio solo conoce la interfaz.

Las tres vistas de transacciones tienen su propio `build_service()`. Es repetición deliberada: extraerlo a una clase base compartida no ahorraría nada y ocultaría el punto donde se inyecta la dependencia, que es justo lo que este flujo debe hacer visible.

### 5 · Se abre el bloque atómico

Todo lo que sigue ocurre dentro de `db_transaction.atomic()`. Si algo falla entre este punto y la última escritura, **no queda rastro**: ni transacción creada ni balance movido.

### 6 · Propiedad y bloqueo, en una sola consulta

```sql
SELECT "finance_account".* FROM "finance_account"
WHERE ("finance_account"."id"      = '9c84f192-…'::uuid
   AND "finance_account"."user_id" = '311ece89-…'::uuid)
ORDER BY "finance_account"."name" ASC
LIMIT 1 FOR UPDATE
```

El `user_id` va en el **mismo `WHERE`** que el `FOR UPDATE`. No hay ventana entre comprobar la propiedad y bloquear la fila: INV-03 e INV-07 se resuelven de un golpe.

Si la cuenta no existe **o es de otro usuario**, la respuesta es la misma: `404`. Devolver `403` en el segundo caso confirmaría que ese identificador está en uso en el sistema. Es la misma política que hace que un login fallido no distinga entre correo inexistente y contraseña incorrecta.

### 7 · La fila se convierte en dominio

`build_snapshot()` traduce el registro a un `AccountSnapshot` inmutable. Es el **único punto del sistema** donde ocurre esa conversión.

El nombre lleva la advertencia incorporada: es una foto, y puede quedar obsoleta. Por eso el constructor validará moneda, archivado y fecha, pero **no** el balance resultante.

### 8–10 · El constructor valida y clasifica

`build()` verifica en orden: monto distinto de cero, monto no negativo, tipo válido, moneda igual a la de la cuenta, fecha no futura, cuenta no archivada. **No reimplementa ninguna regla**: delega en `TransactionRules`.

Solo después llama al categorizador. El orden importa: **un monto cero no gasta una llamada al proveedor externo**, y hay un test que lo verifica.

El categorizador nunca propaga excepciones. Si el proveedor de IA falla, alucina una categoría inexistente o devuelve una confianza fuera de rango, resuelve internamente y entrega una sugerencia del respaldo determinista. El servicio no necesita saber qué ocurrió.

`build()` devuelve un `TransactionDraft`, no un modelo. Cuando el draft existe, ya es válido.

### 11–12 · La invariante que el constructor dejó pendiente

```python
nuevo_balance = BalanceCalculator.apply(snapshot.balance, draft.amount, draft.transaction_type)
TransactionRules.ensure_balance_allowed(snapshot.account_type, nuevo_balance)
```

INV-14 se verifica **aquí y no en el constructor**, porque ahora el saldo es autoritativo: la fila está bloqueada y nadie más puede moverla. Una cuenta de crédito admite quedar en negativo; efectivo y banco no.

### 13 · Resolución de la categoría

El nombre que devolvió el categorizador se resuelve contra la tabla. Si no existiera, sería `CategoryNotFoundError` — pero **no puede no existir**: un test de contrato verifica que todo nombre que el motor de reglas puede emitir está sembrado en el catálogo. Si alguien agrega una regla con un nombre nuevo, ese test falla antes de que falle un usuario.

Se comprueba además que el `applies_to` de la categoría coincida con el tipo del movimiento: una categoría de ingreso sobre un gasto es `CategoryTypeMismatchError`.

### 14–15 · Persistencia

```python
def _draft_to_model_kwargs(self, draft, account, category): ...
```

Ocho asignaciones explícitas donde una conversión automática del dataclass habría bastado. Es deliberado: `amount` es un `Money` y la columna un `DecimalField`, los enumerados se persisten por su valor, y el identificador de cuenta se reemplaza por la instancia. **Escribir el mapeo a mano es lo que hace visible dónde está la frontera.**

El balance se persiste con `update_fields=["balance", "updated_at"]`. `updated_at` va nombrado explícitamente: con `update_fields`, un campo `auto_now` que no aparezca en la lista simplemente no se actualiza.

### 16 · La respuesta

`201 Created` con la transacción serializada. Y si algo falló, la vista **no traduce nada**: no contiene un solo `try/except`. El manejador global convierte la excepción según su superclase.

---

## Caminos de fallo

| Situación | Excepción | HTTP |
|-----------|-----------|------|
| Sin token | — | 401 |
| Cuenta inexistente o ajena | `AccountNotFoundError` | 404 |
| Monto cero | `ZeroAmountError` | 422 |
| Monto negativo | `NegativeAmountError` | 422 |
| Tipo inválido | rechazado por el serializer | 400 |
| Moneda distinta a la de la cuenta | `CurrencyMismatchError` | 422 |
| Fecha futura | `FutureTransactionDateError` | 422 |
| Cuenta archivada | `ArchivedAccountError` | 409 |
| El gasto dejaría negativa una cuenta que no lo admite | `NegativeBalanceNotAllowedError` | 409 |
| Categoría inexistente | `CategoryNotFoundError` | 404 |
| Categoría del tipo equivocado | `CategoryTypeMismatchError` | 422 |
| El proveedor de IA falla | **ninguna** | 201, con respaldo |

La última fila es el requisito de producto: Finty es *AI-augmented*, no *AI-first*. **Que la IA falle no es un error del sistema**, es un caso previsto que degrada a reglas deterministas y sigue.

### Todo o nada

Un fallo en cualquier punto entre el paso 5 y el 15 revierte el bloque completo. Hay tests que verifican que, tras un fallo forzado en la persistencia, el conteo de filas es idéntico al de antes y el balance no se movió.

### Concurrencia

Dos peticiones simultáneas sobre la misma cuenta se serializan: la segunda espera en el `FOR UPDATE` hasta que la primera confirme. Sin el bloqueo, ambas leerían el mismo balance de partida y una de las dos se perdería.

---

## Evidencia de ejecución

```console
$ curl -X POST http://localhost:8000/api/v1/transactions/ \
    -H "Authorization: Token e699f52b…" \
    -H "Content-Type: application/json" \
    -d '{"account_id":"9c84f192-…","amount":"120000.00","type":"expense",
         "occurred_on":"2026-08-20","description":"Almuerzo en el restaurante"}'

HTTP/1.1 201 Created
{
  "id": "4f2a…",
  "amount": "120000.00",
  "type": "expense",
  "category_name": "Alimentación",
  "categorization_source": "rule",
  "categorization_confidence": 0.75,
  "occurred_on": "2026-08-20"
}
```

El recorrido completo son **seis consultas**: bloqueo de la cuenta, resolución de la categoría, inserción del movimiento, actualización del balance y las dos de control transaccional. Sin consultas N+1 y sin lecturas redundantes.

Y con el mismo cuerpo, cambiando solo una variable de entorno:

```
CATEGORIZER_PROVIDER=RULE  →  source=rule   category=Alimentación   confidence=0.75
CATEGORIZER_PROVIDER=MOCK  →  source=mock   category=Otros gastos   confidence=1.00
CATEGORIZER_PROVIDER=AI    →  source=rule   category=Alimentación   confidence=0.75
```

---

## Qué aporta cada capa

| Capa | Aporte en este flujo | Si desapareciera |
|------|---------------------|------------------|
| **Presentación** | Traduce HTTP y elige la implementación | La lógica quedaría atada a HTTP y no se podría invocar desde un comando |
| **Servicios** | Orquesta, controla la transacción y el bloqueo | Las reglas se dispersarían entre vistas y modelos |
| **Dominio** | Contiene las reglas y las hace cumplir | Las invariantes serían convenciones que alguien recuerda a veces |
| **Persistencia** | Almacena y defiende con constraints | Un `INSERT` directo podría dejar datos imposibles |

La consecuencia práctica es que **este mismo flujo se puede invocar desde una API móvil, un comando o un consumidor de eventos** sin duplicar una línea: solo cambia quién llama a `register_transaction`.
