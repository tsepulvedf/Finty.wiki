# 2. Modelo de dominio

## Mapa de bounded contexts

El sistema completo se modeló en cinco contextos delimitados. La Entrega 1 implementa dos.

```mermaid
flowchart LR
    ID["UserIdentityContext<br/><i>Generic</i><br/>IMPLEMENTADO"]
    FD["FinancialDataContext<br/><b>Core</b><br/>IMPLEMENTADO"]
    AN["AnalyticsInsightsContext<br/><i>Core</i><br/>fuera de alcance"]
    RC["RecommendationContext<br/><i>Core</i><br/>fuera de alcance"]
    SB["SubscriptionBillingContext<br/><i>Supporting</i><br/>fuera de alcance"]

    ID -->|Customer-Supplier| FD
    FD -.->|Customer-Supplier| AN
    AN -.->|Customer-Supplier| RC
    SB -.->|Customer-Supplier| ID

    style ID fill:#1a7fa0,color:#ffffff
    style FD fill:#0d3b4f,color:#ffffff
    style AN fill:#e8e8e8,color:#666666
    style RC fill:#e8e8e8,color:#666666
    style SB fill:#e8e8e8,color:#666666
```

`finance` consume la identidad del usuario autenticado. No hay acoplamiento inverso: `identity` no sabe que existen cuentas ni transacciones.

**Una relación se dejó fuera a propósito.** El diseño original incluía `RecommendationContext → FinancialDataContext` como *Conformist*, lo que cierra un ciclo en el mapa. Los ciclos entre contextos son una señal de que la comunicación debería ser por eventos de dominio y no por llamada directa. En vez de arrastrar esa deuda, la relación queda pendiente de rediseño.

---

## Alcance implementado

| # | Clase | Contexto | Entrega 1 |
|---|-------|----------|-----------|
| 1 | `User` | identity | ✅ |
| 2 | `UserProfile` | identity | ✅ |
| 3 | `Account` | finance | ✅ |
| 4 | `Transaction` | finance | ✅ |
| 5 | `Category` | finance | ✅ |
| 6 | `Money` | core | ✅ |
| 7 | `AccountType` | finance | ✅ |
| 8 | `TransactionType` | finance | ✅ |
| 9 | `CategorySuggestion` | finance | ✅ |
| 10 | `Categorizer` | finance | ✅ |
| 11 | `BalanceCalculator` | finance | ✅ |
| 12–20 | `Insight`, `SpendingPattern`, `Dashboard`, `Recommendation`, `RiskProfile`, `InvestmentPlan`, `Subscription`, `SubscriptionPlan`, `Payment` | analytics · recommendation · subscription | ⛔ |

**Cobertura: 11 de 20 clases = 55 %.**

### Clases de soporte que no entran al conteo

Durante la implementación aparecieron cuatro clases más. **No están en el denominador** porque no son conceptos del lenguaje ubicuo: nadie razona sobre ellas al hablar del negocio. Existen para sostener la frontera entre capas.

| Clase | Función |
|-------|---------|
| `CategorizationSource` | Procedencia de una clasificación: `ai`, `rule`, `manual`, `mock` |
| `AccountSnapshot` | Lectura inmutable de la raíz de agregado que **entra** al dominio |
| `TransactionDraft` | Resultado validado que **sale** del dominio hacia la persistencia |
| `AccountDraft` | Equivalente para la creación de cuentas |

Por la misma razón quedan fuera los constructores, la fábrica, los categorizadores concretos y los servicios: son mecanismos de construcción y orquestación, no vocabulario del negocio.

---

## El agregado

`Account` es la **raíz de agregado** y el punto de consistencia del balance. `Transaction` es una entidad **dentro** del agregado: no se modifica sin pasar por la raíz.

La consecuencia práctica es concreta. Toda escritura de transacciones ocurre dentro de un bloque atómico con bloqueo de la fila de la cuenta:

```sql
SELECT ... FROM finance_account
WHERE id = '…' AND user_id = '…'
FOR UPDATE
```

El `user_id` va en el **mismo `WHERE`** que el `FOR UPDATE`: la propiedad (INV-03) y el bloqueo (INV-07) se resuelven en una sola consulta, sin ventana entre comprobar y bloquear.

---

## Diagrama de clases

```mermaid
classDiagram
    direction TB

    class Money {
        <<Value Object>>
        +Decimal amount
        +str currency
        +add(other) Money
        +subtract(other) Money
        +negate() Money
        +is_zero() bool
    }

    class AccountType {
        <<Value Object>>
        +CASH$
        +BANK$
        +CREDIT$
        +allows_negative_balance() bool
    }

    class TransactionType {
        <<Value Object>>
        +INCOME$
        +EXPENSE$
        +sign() int
    }

    class CategorizationSource {
        <<Value Object>>
        +AI$
        +RULE$
        +MANUAL$
        +MOCK$
    }

    class CategorySuggestion {
        <<Value Object>>
        +str category_name
        +float confidence
        +CategorizationSource source
        +is_confident(threshold) bool
    }

    class AccountSnapshot {
        <<Value Object>>
        +UUID account_id
        +str currency
        +AccountType account_type
        +bool is_archived
        +Money balance
    }

    class TransactionDraft {
        <<Value Object>>
        +UUID account_id
        +Money amount
        +TransactionType transaction_type
        +date occurred_on
        +str category_name
        +signed_amount() Money
    }

    class Categorizer {
        <<interface>>
        +categorize(description, amount, type)* CategorySuggestion
    }

    class BalanceCalculator {
        <<Domain Service>>
        +apply(balance, amount, type)$ Money
        +revert(balance, amount, type)$ Money
        +recompute(opening, movements)$ Money
    }

    class TransactionRules {
        <<Domain Service>>
        +ensure_amount_not_zero(amount)$
        +ensure_currency_matches(a, b)$
        +ensure_date_not_future(day, today)$
        +ensure_account_is_active(is_archived)$
        +ensure_categorized(name)$
        +ensure_balance_allowed(type, balance)$
    }

    class User {
        <<Model>>
        +UUID id
        +str email
    }

    class UserProfile {
        <<Model>>
        +str display_name
        +str preferred_currency
        +bool onboarding_completed
    }

    class Account {
        <<Model — Aggregate Root>>
        +UUID id
        +str name
        +str type
        +Decimal opening_balance
        +Decimal balance
        +str currency
        +bool is_archived
    }

    class Transaction {
        <<Model>>
        +UUID id
        +Decimal amount
        +str type
        +str description
        +date occurred_on
        +str categorization_source
        +float categorization_confidence
    }

    class Category {
        <<Model>>
        +UUID id
        +str name
        +str applies_to
    }

    User "1" -- "1" UserProfile
    User "1" -- "*" Account
    Account "1" o-- "*" Transaction : aggregate
    Category "1" -- "*" Transaction

    Categorizer ..> CategorySuggestion : returns
    CategorySuggestion ..> CategorizationSource
    BalanceCalculator ..> Money
    TransactionRules ..> AccountType
    TransactionDraft ..> Money
    AccountSnapshot ..> AccountType
```

---

## Objetos de valor

Todos son inmutables de verdad: `@dataclass(frozen=True)` o `enum.StrEnum`. Intentar reasignar un atributo lanza `FrozenInstanceError`.

| Objeto | Igualdad | Validaciones destacadas |
|--------|----------|-------------------------|
| `Money` | Por valor y moneda | Rechaza `float` **y** `bool`; cuantiza a 2 decimales con `ROUND_HALF_UP`; operar entre monedas distintas lanza `CurrencyMismatchError` |
| `AccountType` | Por valor | Conjunto cerrado; expone `allows_negative_balance()` |
| `TransactionType` | Por valor | Conjunto cerrado; expone `sign()` |
| `CategorizationSource` | Por valor | Cuatro procedencias distinguibles |
| `CategorySuggestion` | Por valor | Nombre no vacío; confianza en `[0, 1]` |

**Dos detalles que parecen menores y no lo son:**

`Money` rechaza `bool` explícitamente. En Python `bool` es subclase de `int`, así que `Money(True, "COP")` habría pasado silenciosamente como un peso.

`TransactionType.sign()` es **la única fuente de verdad** sobre cómo un movimiento afecta un balance. La alternativa natural —`if tipo == INCOME: balance + monto else: balance - monto` dentro de `BalanceCalculator`— habría duplicado en la capa de cálculo un conocimiento que pertenece al tipo. Con `sign()`, añadir un tercer tipo de movimiento se resuelve en un solo lugar.

---

## Catálogo de invariantes

Catorce invariantes, cada una asignada a la capa donde se hace cumplir.

| ID | Invariante | Capa | Mecanismo |
|----|-----------|------|-----------|
| INV-01 | Usuario autenticado para operar | Middleware | `IsAuthenticated` global de DRF |
| INV-02 | Transacción pertenece a cuenta existente | DB | `ForeignKey(PROTECT, null=False)` |
| INV-03 | Cuenta pertenece al usuario | Servicio | Consulta filtrada por `user` en el mismo `WHERE` que el bloqueo |
| INV-04 | Monto distinto de cero | Dominio + DB | `TransactionRules` **y** `ck_transaction_amount_not_zero` |
| INV-05 | Pago exitoso antes de activar suscripción | — | Fuera de alcance |
| INV-06 | Premium requiere suscripción activa | — | Fuera de alcance |
| INV-07 | `balance = opening_balance + Σ movimientos` | Dominio | `BalanceCalculator` bajo `SELECT … FOR UPDATE` |
| INV-08 | Categoría obligatoria tras el procesamiento | Dominio | `TransactionRules.ensure_categorized` en `build()` |
| INV-09 | Tipo de transacción válido | Dominio + DB | `StrEnum` **y** `ck_transaction_type_valid` |
| INV-10 | Email único por usuario | DB | `unique=True` |
| INV-11 | Moneda de la transacción igual a la de la cuenta | Dominio | `Money` lanza `CurrencyMismatchError` |
| INV-12 | Fecha de transacción no futura | Dominio | `ensure_date_not_future`, con el reloj inyectable |
| INV-13 | No se elimina cuenta con transacciones | DB | `on_delete=PROTECT` |
| INV-14 | Cuenta que no admite saldo negativo no queda negativa | Dominio | `allows_negative_balance()` + verificación bajo bloqueo |

### Defensa en profundidad, no duplicación accidental

INV-04 e INV-09 aparecen en dos capas. **El dominio es la fuente autoritativa**; la constraint de base es la red de seguridad ante escrituras que evadan la capa de servicios: el shell de Django, una migración de datos, un proceso batch futuro.

Las ocho constraints existen físicamente y se pueden inspeccionar:

```sql
ck_transaction_amount_not_zero    CHECK (NOT amount = 0::numeric)
ck_transaction_type_valid         CHECK (type = ANY (ARRAY['income','expense']))
ck_transaction_confidence_range   CHECK (confidence IS NULL OR confidence BETWEEN 0.0 AND 1.0)
ck_account_type_valid             CHECK (type = ANY (ARRAY['cash','bank','credit']))
ck_account_currency_length        CHECK (length(currency) = 3)
ck_account_opening_balance_sign   CHECK (type = 'credit' OR opening_balance >= 0)
ck_category_applies_to_valid      CHECK (applies_to = ANY (ARRAY['income','expense']))
uniq_account_name_per_user        UNIQUE (user_id, name)
```

### Dos invariantes que revelaron supuestos ocultos

**INV-07 estaba mal formulada, y lo descubrió un test.**

La formulación original era `balance = SUM(transacciones)`. Un test que comparaba el balance persistido contra el recalculado empezó a fallar por una diferencia de exactamente el saldo con que se había abierto la cuenta.

No era un error de código: la fórmula **asumía tácitamente que toda cuenta abre en cero**, y ese supuesto nunca se había hecho explícito. Una cuenta creada con un millón guardaba ese millón en `balance`, pero `balance` es el saldo *actual*, no el de apertura. Al reparar, el recálculo partía de cero y la cuenta perdía su millón.

La corrección fue una columna `opening_balance` inmutable tras la creación, y la reformulación de la invariante:

```
balance = opening_balance + Σ movimientos
```

La lección quedó registrada como decisión de arquitectura: **una invariante debe enunciar todas sus precondiciones**, incluidas las que parecen obvias.

La migración que introdujo la columna no asume cero para los datos existentes: despeja el término independiente con `opening_balance = balance − Σ(monto × signo)`. Se verificó destruyendo la columna y reconstruyéndola sobre datos reales.

**INV-12 no tiene constraint de base, y es correcto.**

PostgreSQL rechaza funciones no inmutables como `CURRENT_DATE` dentro de un `CHECK`: una fila válida hoy dejaría de serlo mañana y la constraint no podría revalidarse. La invariante vive solo en el dominio, con el reloj inyectable para que los tests no dependan de la hora de ejecución.

Hay un test que documenta que la base **sí** acepta una fecha futura, precisamente para que quede claro que la defensa está en `TransactionRules` y no es un olvido.

---

## Auditar las invariantes sobre datos reales

`recompute_balance` existía en el servicio pero no tenía forma de invocarse. Un comando de gestión lo expone:

```bash
$ python manage.py verify_invariants
$ python manage.py verify_invariants --fix --user ana@finty.co
```

Recorre las cuentas, compara el balance persistido contra el derivado del dominio y reporta las desviaciones. **Sale con código 1 si encuentra alguna**, lo que lo hace encadenable en un pipeline.

Dos decisiones de esa herramienta merecen mención:

**No reimplementa la aritmética.** Es tentador escribir la suma a mano para tener una "segunda opinión independiente"; sería lo contrario. Al duplicar la fórmula, la copia podría contener el mismo error que el original y la auditoría lo confirmaría en lugar de detectarlo. Usa `BalanceCalculator.recompute`, el mismo del servicio, y lo que compara es el valor **persistido** contra el **derivado** —que es donde de verdad puede haber divergencia.

**`--fix` no corrige INV-08.** Un balance desviado se recalcula porque hay una fuente de verdad: los movimientos. Una transacción con procedencia pero sin categoría no tiene reparación mecánica; alguien tiene que decidir cuál era. Un `--fix` que la "arreglara" estaría inventando datos.

Incluso el comando de mantenimiento respeta INV-03: `recompute_balance` exige el propietario porque su consulta va filtrada por usuario. Ni una tarea de administración alcanza la cuenta de otro sin nombrarlo.

---

## Lenguaje ubicuo

| Término | Contexto | En código | Sinónimos prohibidos |
|---------|----------|-----------|---------------------|
| Cuenta | finance | `Account` | Wallet, BalanceAccount |
| Transacción | finance | `Transaction` | Movement, Operation |
| Categoría | finance | `Category` | Tag, Label |
| Dinero | core | `Money` | Amount a secas |
| Clasificador | finance | `Categorizer` | Classifier, Tagger |
| Sugerencia de categoría | finance | `CategorySuggestion` | Prediction, Guess |
| Usuario | identity | `User` | Client, Customer |
| Perfil de usuario | identity | `UserProfile` | Profile, ambiguo con `RiskProfile` |

**Polisemias resueltas:** `Plan` se separa en `InvestmentPlan` y `SubscriptionPlan`; `Profile` en `UserProfile` y `RiskProfile`; `Transaction` —el movimiento del usuario— se distingue de `Payment` —el cobro de suscripción—.

Hay una colisión adicional que no viene del negocio sino de Python: `django.db.transaction`. En todo el código se importa como `db_transaction`, para que `Transaction` siga significando la entidad del dominio y nada más.
