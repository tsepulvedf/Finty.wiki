# 6. Estrategia de API Gateway

## El problema que resuelve

Sin un punto de entrada único, cada cliente tiene que conocer la ubicación física de cada componente del sistema. Si un servicio cambia de puerto, de máquina o de nombre, **todos los clientes se rompen**. Y cada preocupación transversal —autenticación, límites de tasa, registro de actividad— termina reimplementada en cada punto de entrada, con implementaciones que divergen entre sí.

El API Gateway resuelve ambas cosas: el cliente conoce **una sola dirección**, y las políticas transversales se aplican **una sola vez**, en la entrada.

```mermaid
flowchart LR
    subgraph CLIENTES
        W["Navegador"]
        M["App móvil<br/><i>futuro</i>"]
        S["Integraciones<br/><i>futuro</i>"]
    end

    GW["/api/v1/<br/><b>Punto de entrada único</b>"]

    subgraph INTERNO
        ID["identity"]
        FIN["finance"]
        AN["analytics<br/><i>futuro</i>"]
    end

    W --> GW
    M --> GW
    S --> GW
    GW --> ID
    GW --> FIN
    GW -.-> AN

    style GW fill:#0d3b4f,color:#ffffff
    style AN fill:#e8e8e8,color:#666666
```

El cliente **no sabe** que existen aplicaciones llamadas `identity` y `finance`. Solo conoce recursos: cuentas, transacciones, categorías, perfil.

---

## Las cuatro funciones críticas

| Función | Cómo se realiza hoy | Hacia dónde evoluciona |
|---------|---------------------|------------------------|
| **Autenticación y autorización** | `IsAuthenticated` como permiso global de DRF, más autenticación por token | Validación del token una sola vez en la entrada, antes de tocar el backend |
| **Límite de tasa** | `DEFAULT_THROTTLE_RATES` de DRF: 60/hora anónimo, 1000/hora autenticado | `limit_req` de Nginx o el complemento equivalente del gateway |
| **Abstracción de enrutamiento** | El cliente conoce `/api/v1/`; los módulos internos son invisibles | El gateway redirige a servicios internos sin que el cliente sepa dónde están |
| **Agregación de datos** | No aplica: monolito, una sola llamada resuelve | El panel consolidado pedirá en una llamada datos de `finance`, `analytics` y `subscription` |

La autenticación global merece énfasis. No está configurada endpoint por endpoint: es el **valor por defecto del sistema**. Abrir un recurso público exige declararlo explícitamente, como ocurre en el registro, el login y la sonda de salud. En una aplicación financiera, olvidar proteger un recurso debe ser difícil.

---

## Contrato de rutas

```
/api/v1/
├── health/                            GET     · pública
├── auth/
│   ├── register/                      POST    · pública
│   └── login/                         POST    · pública
├── profile/                           GET PUT
├── accounts/                          GET POST
│   ├── {id}/                          GET PUT DELETE
│   └── {id}/archive/                  POST
├── categories/                        GET     · solo lectura
│   └── {id}/                          GET
└── transactions/                      GET POST
    ├── {id}/                          GET DELETE
    └── {id}/categorize/               POST
```

Las rutas de transacciones usan el convertidor `<uuid:pk>`: un identificador con forma inválida **ni siquiera llega a la vista**. El enrutador lo rechaza antes.

---

## El cliente se sirve desde el mismo origen

La ruta raíz `/` entrega una página estática que consume `/api/v1/` por JSON. Se registra en `config/urls.py`, **no** en el contrato REST de ningún contexto de negocio: servir un cliente es configuración del proyecto, no una operación de dominio.

Dos consecuencias, ambas buscadas:

**No hace falta CORS.** Al compartir origen con la API, no se necesita `django-cors-headers` ni cabeceras de origen cruzado. Una dependencia menos y una superficie de configuración menos.

**Django no renderiza datos.** La plantilla no recibe contexto: el HTML llega vacío y se llena con las respuestas de la API. Hay un test que falla si aparece una interpolación de plantilla en el archivo, y otro que verifica que la vista no sobreescribe `get_context_data`.

Esa segunda parte es la que importa. Si la página se renderizara con datos del servidor, el proyecto estaría demostrando exactamente lo contrario de lo que defiende: volveríamos al monolito acoplado donde los datos y la presentación viajan juntos, y un cliente distinto —una aplicación móvil, una integración— recibiría HTML que no sabe interpretar.

El detalle se documenta en [Capa de presentación](07-Capa-de-presentacion).

---

## Velocidad o control: cómo se eligió cada vista

DRF ofrece dos niveles de abstracción, y usar uno solo para todo sería dogma, no criterio. La pregunta es una: **¿esta operación solo lee y escribe filas, o aplica reglas de negocio?**

| Recurso | Clase | Razón |
|---------|-------|-------|
| `categories/` | `ReadOnlyModelViewSet` | Catálogo puro. Interponer un servicio que solo reenviara el queryset sería ceremonia vacía |
| `accounts/` | `ModelViewSet` | CRUD, pero con reglas: propiedad, unicidad de nombre, protección al borrar. **Toda escritura delega en `AccountService`** |
| `transactions/` | `APIView` | Transacción de negocio: orquesta fábrica, constructor, bloqueo y dos escrituras |

`AccountViewSet` es un `ModelViewSet` que **no toca el ORM**: `get_queryset`, `create`, `update` y `destroy` están sobreescritos para pasar por el servicio. Un `ModelViewSet` estándar habría escrito filas directamente y saltado INV-03, INV-13 y la unicidad de nombre.

`CategoryViewSet`, en cambio, **sí** usa el ORM directamente, y es correcto. La asimetría entre ambos es precisamente la evidencia del criterio: donde hay reglas que orquestar, hay servicio; donde no las hay, un servicio sería una capa vacía.

En `transactions/`, la `APIView` da control explícito. El listado pagina con cuatro líneas visibles en lugar de heredar el comportamiento de un genérico, que es justo lo que se busca en un endpoint que hay que poder razonar en detalle.

---

## Los serializers como adaptadores

Los modelos manejan tipos que HTTP no entiende: `Decimal`, `UUID`, fechas con zona horaria, instancias de clases. Los serializers traducen entre ese mundo y JSON, en ambos sentidos.

La regla que los mantiene en su sitio: **el serializer valida la sintaxis, el servicio valida la semántica.** Poner una regla de negocio en un serializer vuelve a acoplar la aplicación, porque esa regla deja de estar disponible para cualquier canal que no sea HTTP.

La frontera es observable desde fuera:

```
POST /accounts/     {"type": "crypto"}          → 400  · el conjunto de valores es formato
POST /transactions/ {"category_name": "Cripto"} → 404  · la existencia es semántica
```

Las salidas usan `ModelSerializer` con `Meta.fields` **explícito**, nunca `"__all__"`. Con el comodín, `user_id` habría entrado solo en la respuesta de cuentas, y cualquier campo nuevo del modelo se filtraría al contrato público sin que nadie lo decidiera. Hay un test que verifica que `user` no aparece en ninguna respuesta.

---

## Códigos de estado

Toda la tabla sale del manejador global de excepciones. **Ninguna vista traduce nada**: no contienen un solo `try/except`.

| Código | Cuándo |
|--------|--------|
| `200` | Consulta, actualización, archivado, recategorización |
| `201` | Creación de usuario, cuenta o transacción |
| `204` | Eliminación |
| `400` | Sintaxis inválida, detectada por el serializer |
| `401` | Sin token, token inválido o credenciales incorrectas |
| `404` | Recurso inexistente **o ajeno** |
| `405` | Método no permitido, p. ej. `POST` sobre categorías |
| `409` | Regla de negocio violada: nombre duplicado, saldo negativo no admitido, cuenta archivada, cuenta con movimientos |
| `422` | Invariante de entidad violada: monto cero, fecha futura, categoría del tipo equivocado |
| `429` | Límite de tasa superado |

La distinción entre `409` y `422` no es cosmética. `422` significa *este dato es inválido en sí mismo*; `409` significa *el dato es válido pero choca con el estado actual del sistema*. Un cliente puede reaccionar distinto a cada uno: el primero pide corregir el formulario, el segundo pide revisar el estado.

**`404` para un recurso ajeno es una decisión de seguridad**, no un descuido. Un `403` confirmaría que ese identificador existe en el sistema, permitiendo enumerar recursos de otros usuarios. Es la misma razón por la que un login fallido no distingue entre correo inexistente y contraseña incorrecta.

---

## Evolución por etapas

```mermaid
flowchart LR
    E1["<b>Hoy</b><br/>Django · urls.py<br/>DRF<br/><i>Entrega 1</i>"]
    E2["<b>Producción</b><br/>Nginx como<br/>proxy inverso"]
    E3["<b>Escala</b><br/>Kong · AWS API Gateway<br/>KrakenD"]

    E1 --> E2 --> E3

    style E1 fill:#0d3b4f,color:#ffffff
    style E2 fill:#1a7fa0,color:#ffffff
    style E3 fill:#cfe6ef,color:#000000
```

| Etapa | Rol del gateway | Qué aporta |
|-------|-----------------|------------|
| **Hoy** | Enrutamiento y punto de entrada único | Contrato estable, autenticación y límites centralizados |
| **Producción** | Proxy inverso | Terminación TLS, archivos estáticos, límites a nivel de red, balanceo |
| **Escala** | Orquestación | Validación de token antes del backend, agregación entre servicios, interruptor de circuito |

### El versionado existe desde el primer día por una razón

`/api/v1/` no es un adorno. Cuando un contexto crezca lo suficiente para extraerse a un servicio propio —`analytics` es el candidato natural—, el gateway podrá enrutar `/api/v2/transactions/` al servicio nuevo mientras `/api/v1/` sigue apuntando al monolito.

Es el **patrón Estrangulador**: no se destruye el monolito para construir algo nuevo, se reemplazan piezas gradualmente sin detener la operación, interceptando el canal HTTP para redirigir peticiones sin que el cliente se entere.

Ese patrón solo funciona si las fronteras internas ya existen. Un monolito donde la lógica está en las vistas no se puede estrangular: no hay por dónde cortar. Por eso el trabajo de las páginas anteriores —capas, servicios, dominio puro— **es lo que hace posible esta estrategia**, y no al revés.

---

## Qué queda fuera y por qué

| Capacidad | Estado | Razón |
|-----------|--------|-------|
| Agregación entre servicios | No aplica | Es un monolito; una llamada ya resuelve |
| Interruptor de circuito | No aplica | No hay servicios remotos que puedan caerse |
| Descubrimiento de servicios | No aplica | Un solo despliegue |
| Documentación OpenAPI generada | Fuera de alcance | Requeriría una dependencia adicional; el contrato está documentado aquí |
| Refresco de token y cierre de sesión | Fuera de alcance | El token es de larga duración; la rotación llega con la Entrega 2 |

Declarar lo que no está es parte del contrato. Un gateway que promete capacidades que no tiene es peor que uno modesto que cumple.
