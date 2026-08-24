# 4. Principios SOLID

SOLID no es una preferencia estética: es el conjunto de reglas que hace que el costo de cambiar el sistema sea lineal en vez de exponencial. En esta página cada principio va acompañado de **dónde se aplica en Finty** y de **cómo se verifica**, porque una afirmación arquitectónica que nadie puede comprobar es una intención, no un hecho.

---

## S · Responsabilidad única

> Una clase debe tener una sola razón para cambiar.

Cada capa tiene una responsabilidad y solo una:

| Componente | Responsabilidad | Lo que **no** hace |
|------------|-----------------|--------------------|
| `api/views.py` | Traducir HTTP ↔ servicio | No calcula, no consulta el ORM, no captura excepciones |
| `api/serializers.py` | Validar **sintaxis** y formato | No consulta la base, no aplica reglas de negocio |
| `services.py` | Orquestar casos de uso | No sabe de HTTP, no reimplementa reglas |
| `domain/` | Contener las reglas | No sabe que existe un framework |
| `models.py` | Persistir | No contiene un solo método de negocio |

**La frontera entre sintaxis y semántica es observable desde fuera.** Al enviar un tipo de cuenta inválido, el serializer lo rechaza como formato; al enviar una categoría inexistente, la rechaza el servicio como semántica:

```
POST /accounts/     {"type": "crypto"}            → 400  (sintaxis)
POST /transactions/ {"category_name": "Cripto"}   → 404  (semántica)
```

Dos códigos distintos porque son dos capas distintas.

### Verificación

`core/tests/test_architecture.py` recorre el AST de cada módulo:

- Cero nodos `ast.Try` en las vistas.
- Cero operadores aritméticos en cuerpos de método de vistas.
- Ninguna llamada `.objects.` en vistas ni serializers.
- En los modelos, solo campos, `Meta` y `__str__`.

El mensaje de fallo del último es explícito a propósito:

> *ADR-03 solo permite campos, Meta y `__str__`. Sobran: `Account.recalculate_balance()`. Un método de negocio en un modelo cuesta el 50 % de la nota de esa sección.*

---

## O · Abierto/cerrado

> Abierto a la extensión, cerrado a la modificación.

Añadir un categorizador nuevo requiere: **crear la clase** y **agregar una entrada al mapa de la fábrica**. Cero cambios en `TransactionService`, en las vistas, en los serializers o en los modelos.

La fábrica se implementó como un diccionario de constructores y no como una cadena de `if/elif`, de modo que la lista de proveedores válidos —la que aparece en el mensaje de error y la que consumen los tests— **deriva de las claves del mapa** y no puede desincronizarse.

### Verificación

El sistema cambia de comportamiento sin recompilar ni editar nada:

```bash
$ CATEGORIZER_PROVIDER=MOCK python manage.py runserver
```

El mismo `POST /transactions/` devuelve una categoría y una procedencia distintas. Es el criterio A-13 y está cubierto por tests que ejercitan los tres proveedores a través de HTTP.

---

## L · Sustitución de Liskov

> Los subtipos deben poder reemplazar a su tipo base sin romper el sistema.

Las tres implementaciones de `Categorizer` son intercambiables. El contrato está declarado en el docstring de la interfaz y es más fuerte que la sola firma del método:

1. **Siempre** devuelve un `CategorySuggestion` válido.
2. **Nunca** propaga excepciones. Si el mecanismo subyacente falla, la implementación resuelve internamente y devuelve una sugerencia de confianza reducida.
3. Es idempotente respecto a la entrada.
4. No persiste nada ni produce efectos de lado observables.

El punto 2 es el que suele romperse. Un `AICategorizer` que dejara escapar un `TimeoutError` sería sintácticamente sustituible y semánticamente no: el servicio tendría que envolverlo en un `try/except` y dejaría de ser agnóstico.

### Verificación

Una suite parametrizada de **648 pruebas** cruza cuatro implementaciones × dos tipos de transacción × catorce descripciones hostiles × cinco propiedades del contrato. Las entradas incluyen cadena vacía, `None`, cinco mil caracteres, emojis e inyección de saltos de línea.

La cuarta implementación es un `AICategorizer` con un cliente que **rota entre lanzar excepciones, alucinar categorías inexistentes y devolver basura**: es el caso donde el contrato es más fácil de romper. Incluye una excepción derivada de `BaseException` para verificar que ni siquiera esas escapan.

Además, la suite completa de registro de transacciones del servicio corre idéntica con las tres implementaciones. Que pase sin cambiar una línea es la prueba de sustituibilidad.

---

## I · Segregación de interfaces

> Nadie debe depender de métodos que no usa.

`Categorizer` expone **un solo método**. No obliga a `MockCategorizer` a implementar configuración de API, tiempos de espera, reintentos ni manejo de credenciales que jamás usará.

El cliente del proveedor externo tampoco se declara como clase base a heredar, sino como un `Protocol` con un único método. Un objeto que cumpla esa forma sirve, sin obligarlo a heredar de nada. Es lo que permite que los tests inyecten dobles de tres líneas.

Las excepciones siguen el mismo criterio: en lugar de una `DomainError` genérica que obligue a inspeccionar mensajes, hay una jerarquía donde cada excepción expresa exactamente una condición. El manejador global traduce **por superclase**, así que agregar una excepción nueva no requiere tocar el manejador.

---

## D · Inversión de dependencias

> Depender de abstracciones, no de implementaciones concretas.

Es el principio que estructura todo el proyecto.

```python
class TransactionService:
    def __init__(self, categorizer: Categorizer):
        self._categorizer = categorizer
```

El servicio recibe la abstracción. **No puede construirse a sí mismo un categorizador**, porque no conoce ninguna implementación concreta. Alguien de más afuera —la vista— tiene que dárselo.

La dirección de la dependencia se invierte respecto al flujo de control: el control va del servicio hacia la infraestructura, pero el código de infraestructura depende de la interfaz que vive en el dominio.

### Verificación

```bash
$ grep -rnE "AICategorizer|RuleBasedCategorizer|MockCategorizer|CategorizerFactory" finance/services.py
$ # sin resultados
```

Los únicos imports de `finance/services.py` son Django, `core.domain`, `finance.domain` y `finance.models`. Nada de `finance.infra`.

**La incomodidad es la evidencia.** Si el servicio pudiera instanciar su propio categorizador, la inversión sería una anotación en un diagrama. Que no pueda es lo que la hace real.

---

## Las reglas se verifican solas

Las 55 pruebas de `core/tests/test_architecture.py` recorren el **árbol de sintaxis abstracta** del código fuente. No son expresiones regulares, y la razón es concreta: un `grep` de `try:|except` sobre las vistas devolvía coincidencias que no eran capturas, porque `raise_exception=True` —el idioma estándar de DRF— contiene la subcadena `except`. Un regex no distingue un nodo del lenguaje de una subcadena dentro de un identificador; el AST sí.

| Regla | Criterio |
|-------|----------|
| El dominio no importa el framework | A-01 |
| Las vistas no capturan excepciones | A-02 |
| Los modelos son anémicos | A-03 |
| La fábrica es conmutable por entorno | A-04 |
| El constructor valida antes de construir | A-05 |
| El balance es consistente | A-06 |
| La propiedad se aplica siempre | A-07 |
| Los categorizadores son sustituibles | A-08 |
| El constructor no conoce el ORM | A-09 |
| El servicio no conoce implementaciones | A-10 |
| Las escrituras ocurren bajo bloqueo | A-11 |
| Toda categoría emitida existe en el catálogo | A-12 |
| La fábrica es observable desde fuera | A-13 |
| La procedencia registrada es veraz | A-14 |
| Las reglas de capas se verifican estructuralmente | A-15 |

### Los tests centinela

Cada recorrido lleva un test que **falla si no encontró archivos que analizar**. No es una precaución teórica.

Uno de esos centinelas descubrió que la detección de modelos buscaba únicamente clases que heredaran de `models.Model`, y que por eso `User` —que hereda de `AbstractUser`— quedaba fuera de las cuatro comprobaciones de modelo anémico. **La suite estaba en verde sin verificar el modelo más importante del sistema.** Podría haber tenido un `save()` sobreescrito o una regla en `clean()` y nadie se habría enterado.

No había violación real que corregir en el código. Pero el test que la habría detectado no la habría detectado.

### Los sabotajes controlados

Una suite de verificación que nunca ha fallado no ha demostrado nada. Por eso se validó introduciendo violaciones a propósito y confirmando que cada una hace fallar el criterio correspondiente antes de revertirla:

| Sabotaje | Criterio que debe fallar |
|----------|--------------------------|
| Importar Django dentro de `finance/domain/` | A-01 |
| Envolver una llamada al servicio en `try/except` en una vista | A-02 |
| Agregar un método de negocio a `Account` | A-03 |
| Importar `RuleBasedCategorizer` en `finance/services.py` | A-10 |

Los cuatro fallaron como se esperaba.

---

## Estado

| Indicador | Valor |
|-----------|-------|
| Tests totales | 1507 |
| Pruebas de arquitectura | 55 |
| Suite de sustituibilidad | 648 |
| Cobertura total | 98 % |
| Cobertura del dominio | 99 % |
| Cobertura de servicios | 97 % |
| Criterios verificados | 15 de 15 |

Las capas donde vive el valor del entregable están entre 96 % y 99 %. La cifra no se persiguió como objetivo: es consecuencia de que las reglas viven en clases pequeñas de Python puro, que se prueban sin base de datos y sin servidor. **781 de esas pruebas corren en menos de un segundo con PostgreSQL apagado**, porque el dominio no lo necesita.
