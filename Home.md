<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Finty — Documentación técnica</h1>
<p><strong>Finty</strong> es una plataforma web B2C de gestión de finanzas personales: permite registrar cuentas y movimientos, clasificarlos automáticamente y consultar el estado financiero consolidado. Está construida como un <strong>monolito Django de grado empresarial</strong> sobre una arquitectura por capas, con la lógica de negocio completamente desacoplada del framework.</p>
<p>Esta Wiki documenta la <strong>Entrega 1</strong>: el diseño arquitectónico, el modelo de dominio, los patrones aplicados y la evidencia de que todo lo afirmado aquí es verificable ejecutando código.</p>
<hr>
<h2>Índice</h2>

Página | Contenido
-- | --
Arquitectura y estructura del proyecto | Los tres anillos, la regla de dependencia y la justificación de cada carpeta
Modelo de dominio | Diagrama de clases, agregado y catálogo de invariantes
Patrones de diseño | Service Layer, Factory Method y Builder, con su evidencia
Principios SOLID | Los cinco principios y cómo se verifica cada uno
Flujo más complejo | Diagrama de secuencia del registro de una transacción
Estrategia de API Gateway | Contrato de rutas, funciones críticas y evolución por etapas

</body></html><!--EndFragment-->
</body>
</html># Finty — Documentación técnica

**Finty** es una plataforma web B2C de gestión de finanzas personales: permite registrar cuentas y movimientos, clasificarlos automáticamente y consultar el estado financiero consolidado. Está construida como un **monolito Django de grado empresarial** sobre una arquitectura por capas, con la lógica de negocio completamente desacoplada del framework.

Esta Wiki documenta la **Entrega 1**: el diseño arquitectónico, el modelo de dominio, los patrones aplicados y la evidencia de que todo lo afirmado aquí es verificable ejecutando código.

---

## Índice

| Página | Contenido |
|--------|-----------|
| **[[Arquitectura y estructura del proyecto](https://claude.ai/chat/01-Arquitectura-y-estructura)](01-Arquitectura-y-estructura)** | Los tres anillos, la regla de dependencia y la justificación de cada carpeta |
| **[[Modelo de dominio](https://claude.ai/chat/02-Modelo-de-dominio)](02-Modelo-de-dominio)** | Diagrama de clases, agregado y catálogo de invariantes |
| **[[Patrones de diseño](https://claude.ai/chat/03-Patrones-de-diseno)](03-Patrones-de-diseno)** | Service Layer, Factory Method y Builder, con su evidencia |
| **[[Principios SOLID](https://claude.ai/chat/04-Principios-SOLID)](04-Principios-SOLID)** | Los cinco principios y cómo se verifica cada uno |
| **[[Flujo más complejo](https://claude.ai/chat/05-Flujo-mas-complejo)](05-Flujo-mas-complejo)** | Diagrama de secuencia del registro de una transacción |
| **[[Estrategia de API Gateway](https://claude.ai/chat/06-API-Gateway)](06-API-Gateway)** | Contrato de rutas, funciones críticas y evolución por etapas |

---

## Estado del proyecto

| Indicador | Valor |
|-----------|-------|
| Tests | 1507, todos en verde |
| Cobertura total | 98 % |
| Cobertura de las capas con lógica | 96 % – 99 % |
| Cobertura del dominio | 99 % |
| Invariantes catalogadas | 14 |
| Criterios de aceptación verificados | 15 de 15 |
| Cobertura del diagrama de clases | 55 % (11 de 20 clases) |

---

## Stack

| Componente | Versión |
|------------|---------|
| Python | 3.11.3 |
| Django | 5.2.11 |
| Django REST Framework | 3.17.1 |
| PostgreSQL | 18.6 |
| pytest · pytest-django · pytest-cov | 8.4.2 · 4.11.1 · 7.0.0 |

Sin dependencias adicionales. Ni clientes HTTP, ni SDK de proveedores de IA, ni librerías de utilidades: todo lo que no aporta el framework está escrito sobre la biblioteca estándar.

---

## Alcance de la Entrega 1

Se implementaron **dos bounded contexts completos** en lugar de fragmentos de los cinco:

| Contexto | Tipo | Estado |
|----------|------|--------|
| `FinancialDataContext` | **Core** | Completo |
| `UserIdentityContext` | Generic | Completo para el alcance |
| `AnalyticsInsightsContext` | Core | Fuera de alcance |
| `RecommendationContext` | Core | Fuera de alcance |
| `SubscriptionBillingContext` | Supporting | Fuera de alcance |

El criterio fue implementar el **camino crítico de extremo a extremo** y no piezas sueltas de muchos contextos. Eso permite que los tres patrones creacionales se demuestren sobre un mismo recorrido real, que las invariantes se ejerciten en las cuatro capas donde viven, y que el flujo completo se pueda ejecutar con `curl` contra un servidor real.

El detalle del corte, con el inventario clase por clase, está en [[Modelo de dominio](https://claude.ai/chat/02-Modelo-de-dominio)](02-Modelo-de-dominio).

---

## Un principio que atraviesa todo el proyecto

> Nada de lo que se afirma en esta documentación depende de la buena voluntad de quien mantiene el código.

Cada regla arquitectónica declarada aquí tiene un test que la verifica recorriendo el **árbol de sintaxis abstracta** del código fuente. Si alguien importa Django dentro del dominio, escribe un método de negocio en un modelo o captura una excepción en una vista, la suite falla y nombra el archivo, la clase y la línea.

Esas pruebas están en `core/tests/test_architecture.py` y se documentan en [[Principios SOLID](https://claude.ai/chat/04-Principios-SOLID)](04-Principios-SOLID).

---

## Documentación complementaria en el repositorio

| Archivo | Contenido |
|---------|-----------|
| `README.md` | Puesta en marcha, variables de entorno y ejecución de tests |
| `docs/ARCHITECTURE.md` | Documento de arquitectura completo, con registro de cambios y decisiones |
| `docs/VERIFICATION.md` | Registro de evidencia: criterios, tests que los demuestran y salidas reales |
| `CLAUDE.md` | Reglas de trabajo que rigen cualquier contribución al repositorio |
