# 1. Arquitectura y estructura del proyecto

## La decisión de fondo

Un monolito puede ser un activo o una deuda, y la diferencia no está en el framework sino en si las fronteras internas existen de verdad. Finty se organiza en **tres anillos concéntricos** donde las dependencias apuntan siempre hacia adentro.

```mermaid
flowchart TB
    subgraph EXT["Infraestructura y Presentación"]
        direction TB
        URLS["config/urls.py · core/api/urls.py<br/>API Gateway"]
        VIEWS["api/views.py<br/>Vistas delgadas"]
        SER["api/serializers.py<br/>Adaptadores"]
        MOD["models.py<br/>ORM"]
        INFRA["infra/<br/>Adaptadores externos"]
        CMD["management/commands/<br/>Comandos"]
    end

    subgraph APP["Servicios · Casos de uso"]
        SVC["services.py"]
    end

    subgraph DOM["Dominio · Python puro"]
        INT["interfaces.py"]
        VO["value_objects.py"]
        LOG["logic.py"]
        BLD["builders.py"]
        EXC["exceptions.py"]
    end

    URLS --> VIEWS
    VIEWS --> SER
    VIEWS --> SVC
    CMD --> SVC
    VIEWS -.->|pide implementación| INFRA
    SVC --> BLD
    SVC --> LOG
    SVC --> MOD
    SVC -->|depende de la abstracción| INT
    INFRA -.->|implementa| INT
    BLD --> VO
    LOG --> VO

    style DOM fill:#0d3b4f,color:#ffffff
    style APP fill:#1a7fa0,color:#ffffff
    style EXT fill:#cfe6ef,color:#000000
```

La flecha punteada entre `infra/` y `interfaces.py` es la que importa: **el flujo de control va hacia afuera, pero la dependencia del código va hacia adentro**. El servicio llama a un categorizador que vive en infraestructura, pero no lo conoce; conoce una interfaz que vive en el dominio, y es la infraestructura quien se adapta a ella.

### Por qué esto no es decoración

La promesa concreta es que **la lógica de negocio es portable**. Si mañana Finty migrara a otro framework web, habría que reescribir el anillo externo y nada más: `domain/` no contiene una sola línea que sepa que Django existe.

Esa afirmación no se sostiene sobre una convención de equipo. Se verifica:

```bash
$ grep -rn "django" core/domain/ finance/domain/
$ # sin resultados
```

Y, de forma más robusta, con un test que recorre el AST de cada módulo del dominio y falla si aparece cualquier import fuera de la biblioteca estándar y del propio dominio.

---

## Estructura real del repositorio

```
finty/
├── manage.py
├── requirements.txt
├── pytest.ini · .coveragerc · conftest.py
├── .env.example
├── RULES.md                         Reglas que rigen toda contribución
├── README.md
│
├── docs/
│   ├── ARCHITECTURE.md              Documento de arquitectura y decisiones
│   └── VERIFICATION.md              Registro de evidencia
│
├── frontend/
│   └── app.html                     Cliente de demostración · consume JSON
│
├── config/                          Proyecto Django
│   ├── settings.py
│   ├── urls.py                      ← API Gateway (Etapa 1)
│   ├── asgi.py · wsgi.py
│
├── core/                            Transversal a los contextos
│   ├── domain/
│   │   ├── value_objects.py         Money · validate_currency_code
│   │   └── exceptions.py            DomainError y su jerarquía
│   ├── api/
│   │   ├── exception_handler.py     DomainError → código HTTP
│   │   └── urls.py                  Router raíz de /api/v1/
│   └── tests/
│       ├── test_money.py
│       ├── test_health.py
│       └── test_architecture.py     ← Verificación de las reglas de capas
│
├── identity/                        UserIdentityContext · Generic
│   ├── models.py                    User · UserProfile
│   ├── exceptions.py
│   ├── services.py                  ProfileService
│   ├── admin.py · migrations/
│   ├── api/
│   │   ├── serializers.py · views.py · urls.py
│   └── tests/
│
└── finance/                         FinancialDataContext · Core
    ├── domain/                      Python puro, sin framework
    │   ├── value_objects.py         Money-adyacentes, enums, drafts, snapshot
    │   ├── exceptions.py            Excepciones del contexto financiero
    │   ├── interfaces.py            Categorizer (ABC)
    │   ├── logic.py                 BalanceCalculator · TransactionRules
    │   └── builders.py              TransactionBuilder · AccountBuilder
    ├── infra/                       Adaptadores hacia el exterior
    │   ├── categorizers.py          AI · RuleBased · Mock
    │   └── factories.py             CategorizerFactory
    ├── models.py                    Account · Transaction · Category
    ├── services.py                  AccountService · TransactionService
    ├── admin.py · migrations/
    ├── management/commands/
    │   └── verify_invariants.py     Auditoría de INV-07 e INV-08
    ├── api/
    │   ├── serializers.py · views.py · urls.py
    └── tests/
```

---

## Justificación carpeta por carpeta

| Carpeta | Anillo | Qué contiene | Qué puede importar |
|---------|--------|--------------|--------------------|
| `*/domain/` | Dominio | Reglas de negocio, objetos de valor, interfaces, constructores | Biblioteca estándar y otros módulos de dominio. **Nada más** |
| `*/services.py` | Servicios | Casos de uso, orquestación, transacciones atómicas | Lo anterior + Django + `models.py` |
| `*/models.py` | Infraestructura | Esquema, relaciones, constraints | Django + enums del dominio, para no duplicar el conjunto de valores válidos |
| `*/infra/` | Infraestructura | Implementaciones de las interfaces del dominio | Lo anterior + Django |
| `*/api/` | Presentación | Traducción HTTP ↔ servicio | Servicios, serializers, factories. **No el dominio directamente** |
| `*/management/commands/` | Presentación | Mecanismos de entrega por línea de comandos | Lo mismo que `api/` |
| `config/` | Presentación | Configuración y enrutamiento | Todo |
| `frontend/` | Cliente | Página estática que consume la API por JSON | **Nada del backend**: se sirve como archivo, sin contexto |
| `core/` | Transversal | Lo compartido entre contextos | Según el subdirectorio |

Que `management/commands/` esté en la misma fila que `api/` no es un detalle menor: **un comando es un mecanismo de entrega igual que una vista**, y por lo tanto no calcula ni decide nada. `verify_invariants` importa exactamente un símbolo del sistema —`AccountService`— y todo lo demás es formateo de salida.

---

## Decisiones que la estructura hace visibles

### `identity` no tiene carpeta `domain/`, `finance` sí

No es una omisión. En el mapa de bounded contexts, `UserIdentityContext` es de tipo **Generic**: autenticar usuarios no es la ventaja competitiva de Finty y no tiene reglas propias más allá de las que Django ya resuelve. `FinancialDataContext` es **Core**: ahí vive el valor del producto.

Esa diferencia se lee en el árbol de directorios. `identity` tiene un `exceptions.py` plano; `finance` tiene cinco módulos de dominio. **La estructura de carpetas refleja el mapa de contextos**, no una plantilla aplicada por igual a todo.

### Los constructores viven en el dominio, y eso obligó a un rediseño

El diseño original hacía que `TransactionBuilder.build()` devolviera una instancia del modelo `Transaction`. Parecía natural y era incorrecto: un módulo de `domain/` que importe `finance.models` arrastra el ORM al núcleo por transitividad. El `grep` de pureza ni siquiera lo detectaría, porque la cadena `django` no aparecería en el archivo.

La solución fueron dos objetos de valor que actúan como frontera:

| Objeto | Dirección | Rol |
|--------|-----------|-----|
| `AccountSnapshot` | Persistencia → Dominio | Lectura inmutable de la raíz de agregado |
| `TransactionDraft` | Dominio → Persistencia | Resultado validado, listo para persistir |

El servicio traduce fila → snapshot al entrar y draft → fila al salir. Esa traducción es explícita, está en un único método (`_draft_to_model_kwargs`) y es deliberadamente verbosa: escribir el mapeo a mano es lo que hace **visible dónde está la frontera**.

El nombre `AccountSnapshot` lleva la advertencia incorporada: es una foto y puede quedar obsoleta. Por eso el constructor valida moneda, archivado y fecha, pero **no** valida que el balance resultante sea admisible —esa verificación necesita el saldo autoritativo bajo bloqueo y pertenece al servicio.

### `core/` existe para no duplicar el lenguaje

`Money` y la jerarquía de excepciones se comparten entre contextos. Duplicarlas habría producido dos definiciones de dinero que podrían divergir, que es exactamente el problema que el lenguaje ubicuo existe para evitar.

### `api/` es un subpaquete y no un archivo suelto

Separar el contrato REST del resto de la app permite añadir un segundo contrato —GraphQL, gRPC, un consumidor de eventos— sin reorganizar nada. Es la misma razón por la que las rutas están versionadas desde el primer día: cuando `/api/v2/` deba apuntar a un servicio extraído mientras `/api/v1/` sigue en el monolito, el cambio no rompe clientes.

### El admin no puede escribir movimientos

`Account` y `Transaction` están en **solo lectura** en el panel de administración: los tres métodos de permiso de escritura devuelven `False` y todos los campos son de solo lectura.

No es una restricción de permisos de usuario, es una decisión arquitectónica. El admin escribe filas directamente por el ORM, **saltándose la capa de servicios**. Crear una transacción desde ahí no actualizaría el balance de la cuenta: INV-07 quedaría violada desde dentro del propio sistema, sin que ninguna capa se enterara.

Las escrituras pasan por los servicios porque es ahí donde viven las invariantes. Permitirlas desde el admin abriría un camino que las evade.

El admin sigue siendo plenamente útil para **inspeccionar** datos, que es para lo que se usa.

### Las migraciones no importan código vivo

Ningún módulo bajo `*/migrations/` importa del dominio, de infraestructura ni de servicios. Una migración es un **artefacto histórico**: debe seguir aplicándose años después aunque el código haya evolucionado o se haya aplastado. Cuando la migración de siembra necesitó los valores de tipo de transacción, se escribieron los literales `"income"` y `"expense"` con un comentario explicando por qué no se importa el enum.

Hay un test que verifica esta regla sobre todas las migraciones del proyecto.

---

## Cómo se verifica todo lo anterior

`core/tests/test_architecture.py` contiene 55 pruebas que recorren el **árbol de sintaxis abstracta** de cada módulo. No son `grep`: un regex sobre texto no distingue un `except` real de la subcadena dentro de `raise_exception=True`, un falso positivo que apareció en este proyecto y motivó el cambio de enfoque.

| Regla verificada | Cómo |
|------------------|------|
| El dominio no importa el framework | Cada nodo `Import` / `ImportFrom` bajo `*/domain/` |
| El dominio no conoce persistencia ni adaptadores | Ídem, contra una lista de módulos vetados |
| Las vistas no capturan excepciones | Cero nodos `ast.Try` en `api/views.py` |
| Las vistas no calculan | Cero operadores aritméticos en cuerpos de método |
| Las vistas no acceden al ORM | Ninguna llamada `.objects.`, con una excepción localizada por posición |
| Los modelos son anémicos | Solo campos, `Meta` y `__str__`; sin `save`, `clean`, `delete` ni `@property` |
| Los servicios no conocen implementaciones concretas | Ningún import de categorizadores ni de la fábrica |
| Los comandos no contienen lógica | Mismo criterio que las vistas |
| Las migraciones no dependen de código vivo | Imports vetados bajo `*/migrations/` |

Además, cada recorrido tiene un **test centinela** que falla si no encontró archivos que analizar. No es una precaución teórica: uno de esos centinelas descubrió que la detección de modelos buscaba únicamente clases que heredaran de `models.Model`, y que por eso `User` —que hereda de `AbstractUser`— quedaba fuera de las cuatro comprobaciones de modelo anémico. La suite estaba en verde sin verificar el modelo más importante del sistema.

Esa es la razón de ser de estos tests: **una suite de verificación que nunca ha fallado no ha demostrado nada**. Por eso se validaron introduciendo violaciones a propósito —un import de Django en el dominio, un `try/except` en una vista, un método de negocio en un modelo, un categorizador concreto en el servicio— y confirmando que cada una hace fallar el criterio correspondiente antes de revertirla.

---

## Hacia dónde apunta esta estructura

El objetivo declarado no es un monolito bonito, sino uno **preparado para dejar de serlo sin dolor**. Cuando `AnalyticsInsightsContext` crezca lo suficiente para justificar su extracción, lo que hay que mover es una carpeta con su dominio, sus servicios y su contrato: el resto del sistema se comunica con ella por una frontera que ya existe.

Esa es la diferencia entre un monolito de grado empresarial y uno que solo funciona: el primero cuesta lineal cambiar, el segundo cuesta exponencial.
