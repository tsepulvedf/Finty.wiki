# 3. Patrones de diseño

Tres patrones estructuran el sistema: **Service Layer** para los casos de uso, **Factory Method** para elegir implementaciones y **Builder** para construir objetos complejos. Ninguno se incluyó como demostración académica: cada uno resuelve un problema concreto que sin él quedaba mal resuelto.

---

## Service Layer

### El problema

Con toda la lógica en las vistas, procesar un registro de transacción desde otro canal —una API móvil, un comando, un consumidor de eventos— obliga a duplicar el código para cambiar el formato de la respuesta. Y la lógica de negocio queda atada al ciclo petición/respuesta de HTTP, imposible de probar sin levantar un servidor.

### La solución

El caso de uso se extrae a una clase de Python que no sabe nada de HTTP.

| Servicio | Responsabilidad |
|----------|-----------------|
| `ProfileService` | Registro, autenticación y perfil de usuario |
| `AccountService` | Ciclo de vida de cuentas, propiedad, bloqueo, auditoría |
| `TransactionService` | Registro, recategorización y eliminación de movimientos |

`AccountService` expone además tres operaciones que sostienen el resto del sistema:

- `get_locked_account()` — obtiene la cuenta con `SELECT … FOR UPDATE`. Solo es válida dentro de un bloque atómico.
- `build_snapshot()` — **el único punto del sistema donde una fila se convierte en objeto de dominio**. Que exista una sola función responsable de esa traducción es lo que mantiene la frontera nítida.
- `audit_balances()` / `audit_categorization()` — diagnóstico de INV-07 e INV-08 sin escribir nada.

### La vista queda declarativa

```python
class TransactionsAPIView(APIView):
    def post(self, request):
        serializer = TransactionInputSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        servicio = self.build_service()
        movimiento = servicio.register_transaction(
            user=request.user, **serializer.validated_data
        )
        return Response(TransactionOutputSerializer(movimiento).data, status=201)
```

Cuatro líneas de trabajo real: validar, construir el servicio, delegar, traducir. **Ninguna vista del proyecto contiene un solo `try/except`.** Las excepciones de dominio suben sin traducción y un manejador global las convierte según su superclase:

| Excepción de dominio | HTTP |
|---------------------|------|
| `ValidationError` y derivadas | 422 |
| `BusinessRuleError` y derivadas | 409 |
| `NotFoundError` y derivadas | 404 |
| `PermissionDeniedError` | 403 |
| `AuthenticationError` | 401 |
| Cualquier otro `DomainError` | 400 |

Ese mapeo hace que toda la tabla de códigos de estado de la API salga de un único archivo, y que agregar una excepción nueva no requiera tocar ninguna vista.

### Evidencia

| Afirmación | Verificación |
|-----------|--------------|
| Las vistas no capturan excepciones | Cero nodos `ast.Try` en `api/views.py` |
| Las vistas no calculan | Cero operadores aritméticos en cuerpos de método |
| Las vistas no acceden al ORM | Ninguna llamada `.objects.`, salvo una excepción localizada por posición |
| Los comandos siguen la misma regla | `verify_invariants` importa exactamente un símbolo del sistema |

---

## Factory Method

### El problema

La categorización de transacciones puede ejecutarse con un modelo de IA, con reglas deterministas, o con un doble en desarrollo. Instanciar el categorizador directamente en el servicio lo ata a una implementación concreta: cambiar de proveedor obligaría a modificar código que ya funciona, violando el principio abierto/cerrado.

Hay además una restricción de producto: Finty es **AI-augmented**, no AI-first. Toda funcionalidad con IA debe seguir operando si la IA falla o se desactiva.

### La solución

```mermaid
flowchart LR
    V["Vista"] -->|pide| F["CategorizerFactory"]
    ENV[".env<br/>CATEGORIZER_PROVIDER"] -->|configura| F
    F -->|devuelve| I["Categorizer<br/><i>interfaz</i>"]
    I -.-> A["AICategorizer"]
    I -.-> R["RuleBasedCategorizer"]
    I -.-> M["MockCategorizer"]
    A -->|degrada a| R
    V -->|inyecta| S["TransactionService"]
    S -->|conoce solo| I

    style I fill:#0d3b4f,color:#ffffff
    style F fill:#1a7fa0,color:#ffffff
```

| Valor | Implementación | Comportamiento |
|-------|----------------|----------------|
| `RULE` | `RuleBasedCategorizer` | Mapa de palabras clave por tipo. Determinista, sin red |
| `AI` | `AICategorizer` | Delega en un cliente inyectado; degrada al respaldo ante cualquier fallo |
| `MOCK` | `MockCategorizer` | Sugerencia fija y configurable, para desarrollo y pruebas |
| otro | — | `ImproperlyConfigured` al arrancar |

### Falla ruidosamente a propósito

Un valor desconocido no degrada en silencio a un categorizador por defecto:

```
CATEGORIZER_PROVIDER=GPT →
ImproperlyConfigured: CATEGORIZER_PROVIDER tiene el valor 'GPT', que no
corresponde a ningun proveedor conocido. Valores validos: RULE, AI, MOCK.
```

En una aplicación financiera, arrancar con una configuración distinta de la que alguien creyó configurar es peor que no arrancar: nadie se enteraría de que producción está clasificando con reglas cuando debía usar el modelo.

### Evidencia: el mismo request, tres resultados

El servidor se reinició con cada valor y se envió **el mismo cuerpo, byte por byte**:

```
CATEGORIZER_PROVIDER=RULE  →  source=rule   category=Alimentación   confidence=0.75
CATEGORIZER_PROVIDER=MOCK  →  source=mock   category=Otros gastos   confidence=1.00
CATEGORIZER_PROVIDER=AI    →  source=rule   category=Alimentación   confidence=0.75
```

Tres comportamientos distintos del sistema **sin editar una línea de código**. Solo cambió una variable de entorno.

El tercer caso merece atención: con `AI` seleccionado pero sin cliente configurado, la procedencia registrada es `rule` y no `ai`. Es correcto: quien clasificó fue el respaldo determinista. **La procedencia describe el mecanismo que realmente clasificó, no el proveedor que estaba configurado.**

Esa distinción no siempre estuvo bien. En una versión anterior, `MockCategorizer` reportaba `rule`, de modo que una transacción creada con el doble de pruebas quedaba registrada como clasificada por el motor de reglas. En datos de desarrollo mezclados con datos reales, esa mentira es indetectable después. Se corrigió agregando `mock` como cuarta procedencia.

### El AI valida lo que le devuelven

`AICategorizer` no confía en la respuesta del proveedor:

- Categoría que no existe en el catálogo → descarta y usa el respaldo. Un modelo que alucina un nombre inexistente rompería la resolución en el servicio.
- Confianza fuera de `[0, 1]` → la recorta al rango.
- Respuesta con forma inesperada, cliente ausente o **cualquier** excepción → respaldo.

La captura incluye `BaseException`, algo que normalmente es mala práctica y aquí es correcto: hay bibliotecas de cliente que señalan expiración con excepciones fuera de `Exception`, y el contrato de la interfaz dice *nunca propaga*.

### Por qué esta fábrica y no la de pagos

El ejemplo canónico del patrón es la pasarela de pagos. Vive en `SubscriptionBillingContext`, que está fuera del alcance de esta entrega. El `CategorizerFactory` es estructuralmente idéntico, está dentro del alcance y responde a una restricción real del producto en lugar de a una hipótesis futura.

---

## Builder

### El problema

Crear una transacción válida exige coordinar cuenta, monto, tipo, fecha, descripción, categoría resuelta, procedencia de la clasificación y confianza. Un constructor posicional con esos parámetros produce tres problemas conocidos:

| Problema | Manifestación |
|----------|---------------|
| **Inconsistencia** | Nada impide construir un objeto en un estado imposible |
| **Carga cognitiva** | Hay que recordar el orden exacto de los argumentos; un error y el sistema calcula mal |
| **Lógica dispersa** | Si cambia una regla, hay que buscar todos los sitios donde se instancia |

### La solución

```python
draft = (
    TransactionBuilder()
    .for_account(snapshot)
    .with_amount(Money("120000", "COP"))
    .of_type(TransactionType.EXPENSE)
    .occurred_on(date(2026, 8, 20))
    .described_as("Almuerzo en el restaurante")
    .categorized_by(categorizer)
    .build()
)
```

El código se lee como un requerimiento de negocio, no como una instrucción de base de datos. Y el objeto **solo existe cuando está completo y es válido**: toda la validación ocurre en `build()`.

### Qué garantiza `build()`

| Verificación | Invariante |
|--------------|------------|
| Campos obligatorios presentes | — |
| Monto distinto de cero | INV-04 |
| Monto no negativo | — |
| Tipo dentro del conjunto válido | INV-09 |
| Cuenta no archivada | — |
| Moneda igual a la de la cuenta | INV-11 |
| Fecha no futura | INV-12 |
| Categoría resuelta si se pidió clasificar | INV-08 |

`build()` **no reimplementa ninguna regla**: delega en `TransactionRules`. No contiene un solo `if` sobre reglas de negocio. Las dos únicas comprobaciones propias son los campos obligatorios y el monto negativo, que son sobre la construcción y no sobre el negocio.

### Tres decisiones deliberadas

**Es de un solo uso.** Una segunda llamada a `build()` falla, y el constructor se marca consumido al inicio, de modo que un `build()` fallido también lo invalida. La razón: el categorizador se invoca **dentro** de `build()`, y permitir reconstrucciones dispararía llamadas repetidas a un colaborador externo. `AccountBuilder`, que no llama a nadie, sí es reutilizable.

**El categorizador se invoca al final**, después de todas las demás invariantes. Un monto cero no gasta una llamada al proveedor externo. Hay un test que lo verifica.

**No verifica INV-14.** El balance resultante depende del saldo autoritativo, que solo es confiable bajo bloqueo. El `AccountSnapshot` es —como su nombre advierte— una foto que puede quedar obsoleta. Esa verificación pertenece al servicio, después del `SELECT … FOR UPDATE`.

En `AccountBuilder` sí se verifica INV-14, porque en la creación el saldo inicial es el único dato en juego y no existe carrera posible. La misma invariante se aplica en distinto lugar según si hay concurrencia de por medio.

### El Builder devuelve un draft, no un modelo

El diseño original hacía que `build()` devolviera una instancia de `Transaction`. Se corrigió: un módulo del dominio que importe los modelos arrastra el ORM al núcleo por transitividad.

```mermaid
flowchart LR
    ORM1[("Fila<br/>Account")] -->|build_snapshot| SNAP["AccountSnapshot"]
    SNAP --> B["TransactionBuilder"]
    B -->|build| DRAFT["TransactionDraft"]
    DRAFT -->|_draft_to_model_kwargs| ORM2[("Fila<br/>Transaction")]

    style SNAP fill:#0d3b4f,color:#ffffff
    style DRAFT fill:#0d3b4f,color:#ffffff
    style B fill:#1a7fa0,color:#ffffff
```

El servicio traduce en ambos sentidos. Ese mapeo es explícito y deliberadamente verboso —ocho asignaciones donde una conversión automática habría bastado— porque `amount` es un `Money` y la columna un `DecimalField`, los enumerados se persisten por su valor, y el identificador de cuenta se reemplaza por la instancia. **Escribir el mapeo a mano es lo que hace visible dónde está la frontera.**

---

## Cómo se articulan los tres

```mermaid
sequenceDiagram
    participant V as Vista
    participant F as CategorizerFactory
    participant S as TransactionService
    participant B as TransactionBuilder

    V->>F: get_categorizer()
    F-->>V: Categorizer (según entorno)
    V->>S: TransactionService(categorizer)
    Note over V,S: Aquí se cierra la inversión de dependencias
    S->>B: for_account(snapshot)…
    B->>B: build() — invariantes del dominio
    B-->>S: TransactionDraft
    S->>S: INV-14 bajo bloqueo
    S-->>V: Transaction persistida
```

La **fábrica** decide qué implementación existe. La **vista** la inyecta. El **servicio** orquesta sin conocerla. El **constructor** valida sin conocer la persistencia.

El punto donde esto se vuelve verificable es un solo comando:

```bash
$ grep -rnE "AICategorizer|RuleBasedCategorizer|MockCategorizer|CategorizerFactory" finance/services.py
$ # sin resultados
```

El servicio no puede construirse a sí mismo un categorizador. Esa incomodidad —alguien de más afuera tiene que dárselo— **es la evidencia de que la inversión es real** y no una anotación en un diagrama.
