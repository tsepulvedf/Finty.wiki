# 7. Capa de presentación

## Qué es y qué no es

`frontend/app.html` es un **cliente de demostración**: un único archivo con HTML, CSS y JavaScript embebidos, sin framework, sin paso de compilación y sin recursos externos. Se sirve desde la raíz del proyecto y consume la API por JSON.

**No pretende ser el producto.** Su propósito es hacer visible, desde el lado del usuario, lo que el backend ya hace. Toda decisión de diseño está subordinada a eso.

| Sí es | No es |
|-------|-------|
| Un consumidor independiente de la API | Una aplicación de producción |
| Un instrumento para evidenciar el backend | Una demostración de habilidad en front end |
| Prueba de que el backend es *headless* | Parte de la arquitectura del backend |

---

## Las cuatro restricciones que lo definen

### 1 · Django no renderiza datos

La plantilla no recibe contexto. El HTML llega vacío al navegador y se llena con lo que devuelve `/api/v1/`.

Es la restricción más importante, porque **si se rompiera, el proyecto estaría demostrando lo contrario de lo que defiende**. Un backend que renderiza HTML con datos no es consumible por una aplicación móvil ni por una integración: esas necesitan datos, no etiquetas.

No depende de la disciplina de nadie. Un test busca interpolaciones de plantilla en el archivo y falla si aparece una; otro verifica que la vista no sobreescribe `get_context_data`.

### 2 · El JavaScript no calcula reglas de negocio

No suma balances, no valida montos, no deduce categorías. Si un saldo aparece en pantalla es porque la API lo devolvió; el rango de la paginación sale del `count` de la respuesta, no de una cuenta local.

Es la misma regla que rige las vistas de Django, extendida al cliente. Duplicar la aritmética en el navegador crearía una segunda fuente de verdad que puede divergir de la primera.

La única operación aritmética del archivo es multiplicar la confianza por cien para mostrar un porcentaje. Eso es formateo.

### 3 · Sin dependencias y sin red externa

Ni `npm`, ni CDN, ni `django-cors-headers`. Un test verifica que no existe ningún `src` ni `href` apuntando a `http(s)://` en el archivo.

La razón es práctica además de arquitectónica: **una sala de sustentación puede no tener red**. El sistema completo funciona con el servidor local y nada más.

### 4 · Toda petición queda registrada

Una única función habla con la API y registra la llamada **antes** de devolver el resultado. No hay forma de hacer una petición que no aparezca en el panel de actividad: es completo por construcción, no por disciplina.

---

## El panel de actividad

La columna derecha registra cada llamada con su método, ruta, código de estado y —cuando hay error— el `code` de la excepción de dominio:

```
POST   /api/v1/auth/register/          201
POST   /api/v1/auth/register/          409  email_already_registered
POST   /api/v1/accounts/               201
POST   /api/v1/transactions/           201
POST   /api/v1/transactions/           422  zero_amount
DELETE /api/v1/accounts/{id}/          409  account_has_transactions
```

Ese panel convierte la interfaz en un **instrumento de demostración**. Hace visible que la tabla completa de códigos de estado sale del manejador global de excepciones y no de condicionales dispersos por las vistas: el mismo mecanismo produce el 409 de un correo duplicado y el 422 de un monto cero, sin que ninguna vista contenga un `try/except`.

Los errores se muestran tal como los envía el backend, sin traducirlos ni reformularlos. Esa fidelidad es parte de lo que se está evidenciando.

---

## La procedencia, visible en pantalla

La tabla de movimientos incluye una columna de procedencia como etiqueta de color:

| Valor | Etiqueta | Significado |
|-------|----------|-------------|
| `rule` | **Reglas** | Clasificó el motor determinista |
| `ai` | **IA** | Clasificó el proveedor externo |
| `mock` | **Simulado** | Clasificó el doble de desarrollo |
| `manual` | **Manual** | Lo eligió el usuario |

Es la parte del cliente que más aporta a la demostración del patrón Factory. Al reiniciar el servidor con otro valor de `CATEGORIZER_PROVIDER` y registrar **el mismo movimiento**, la etiqueta cambia en pantalla:

```
RULE  →  Alimentación   [Reglas]     75 %
MOCK  →  Otros gastos   [Simulado]  100 %
```

Mismo JSON enviado, mismo código fuente, resultado distinto. El patrón deja de ser un diagrama.

Y muestra también la distinción que sostiene el criterio de veracidad: con el proveedor de IA seleccionado pero sin cliente configurado, la etiqueta dice **Reglas**, no **IA**, porque quien clasificó fue el respaldo determinista.

---

## Lo que muestra la interfaz

| Pantalla | Qué evidencia del backend |
|----------|---------------------------|
| Registro e inicio de sesión | Autenticación por token; correo duplicado y contraseña débil con sus códigos |
| Panel de cuentas | Las **dos** columnas de saldo: apertura inmutable y saldo vivo |
| Crear cuenta | Saldo inicial negativo permitido solo en crédito (INV-14) |
| Movimientos | Clasificación automática con procedencia y confianza |
| Registrar movimiento | Invariantes en vivo: monto cero, fecha futura, cuenta archivada |
| Recategorizar | La categoría cambia y **el saldo no se mueve** |
| Eliminar movimiento | El saldo se revierte |
| Eliminar cuenta con movimientos | Protección de historial (INV-13) |
| Filtros y paginación | Contrato de consulta validado antes de llegar al servicio |

---

## El admin quedó en solo lectura

Con la interfaz disponible, el panel de administración de Django dejó de ser necesario para operar y pasó a ser un riesgo: escribe filas directamente por el ORM, **evadiendo la capa de servicios**. Crear una transacción desde ahí no actualizaría el balance de la cuenta.

`Account` y `Transaction` están ahora en solo lectura, con el mismo criterio que ya aplicaba a `Category`. Un test verifica además que el formulario de alta responde `403`: los métodos de permiso podrían estar bien y la URL seguir siendo alcanzable con una petición manual.

El admin conserva el permiso de lectura, y hay un test que lo fija para que nadie endurezca el blindaje hasta dejarlo inservible para inspeccionar.

---

## Qué queda fuera, y por qué

| Ausencia | Razón |
|----------|-------|
| Framework de front end | Añadiría un paso de compilación y una superficie que no se está evaluando |
| Persistencia de sesión | El token vive en memoria: recargar cierra sesión, que es lo correcto en una demostración |
| Diálogos propios para renombrar y recategorizar | Se usa el del navegador; un modal propio serían decenas de líneas sin aportar a lo que se demuestra |
| Diseño responsivo | El producto es de escritorio primero, con alta densidad de información |
| Gestión de errores de red | El servidor es local; un fallo de red no es un caso que este cliente deba cubrir |

Declarar lo que no está es parte del contrato. Un cliente modesto que cumple su propósito es preferible a uno que promete ser el producto y no lo es.