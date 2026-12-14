# Diseño Técnico y Propiedades de Correctitud (`design.md`) — `FEAT-001`

> **Trazado a**: [requirements.md](./requirements.md) v1.4.3
> **Gobernado por**: `product.md`, `structure.md`, `tech.md`, `security-policies.md` y `testing-tdd.md`

## Overview

La Feature añade un cálculo puro de IVA y lo expone mediante una API pública y una única página HTML servidas por la misma aplicación FastAPI. No crea tablas, sesiones de base de datos ni datos persistidos.

### Decisiones clave

- El dominio opera solo con `Decimal`; la API recibe y devuelve strings decimales para no aceptar ni producir `float`. En cada respuesta `200`, `neto` representa el valor de entrada con dos decimales y `tasa` conserva exactamente el string recibido.
- La API existe solo en `POST /api/calculos-iva`. La Página existe solo en `GET /`. El enrutamiento desactiva redirecciones de barra final y clasifica cualquier otro path como `404`.
- Un middleware global aplica el límite de 1024 bytes antes de clasificar path o método para toda solicitud. Si el encabezado `Content-Length` supera el límite, rechaza sin leer el cuerpo; si falta o no es fiable, cuenta bytes durante la lectura y aborta al byte 1025 antes de invocar el router o el parser JSON.
- La aplicación genera un identificador de correlación antes de cada respuesta generada por la aplicación y lo agrega a todos esos resultados. Los handlers de error construyen objetos cerrados, constantes y sanitizados. Las respuestas de protocolo que el servidor HTTP genera antes de invocar la aplicación están fuera de alcance.
- La validación de `POST /api/calculos-iva` es posterior al límite, al path y al método. Un lector JSON detecta miembros duplicados mediante `object_pairs_hook`; Pydantic v2 con `strict=True` y `extra="forbid"` completa la validación estructural.
- CORS está desactivado. No se agrega middleware CORS ni se emiten encabezados `Access-Control-Allow-*`; `OPTIONS` sigue el camino de `405`.
- El navegador envía exactamente una solicitud `POST` a `/api/calculos-iva`, sin query y con exactamente un encabezado `Content-Type: application/json`, en cada activación del control de consulta. El objeto JSON conserva `input.value` y `select.value` literalmente como `neto` y `tasa`, sin `trim`, conversión numérica ni transformación regional, incluidos los valores que la API rechazará. Para un `200`, escribe los resultados exclusivamente con `textContent` y vacía `#error-calculo.textContent`; ante otro estado de API o una falla de red, vacía los resultados y escribe el mensaje constante definido mediante `textContent`. La evidencia automatizada de esta conducta es inspección estática trazable del HTML y JavaScript entregado; la comprobación visual en navegador es manual durante la demo y no incorpora dependencias.
- La app se crea con `docs_url=None`, `redoc_url=None`, `openapi_url=None` y sin encabezados que revelen versiones.

## Architecture

El diseño mantiene las capas del proyecto. El dominio no depende de FastAPI, SQLAlchemy ni presentación. El router obtiene el servicio desde `wiring.py`, aunque el servicio sea puro, para respetar la regla de composición de `structure.md`.

```mermaid
sequenceDiagram
    actor V as Visitante
    participant MW as Middleware global
    participant R as Clasificador de ruta y método
    participant P as Parser estricto
    participant S as Servicio de aplicación
    participant D as Dominio Decimal

    V->>MW: solicitud HTTP
    MW->>MW: genera correlation ID
    alt cuerpo > 1024 bytes
        MW-->>V: 413 Problema sanitizado
    else cuerpo <= 1024 bytes
        MW->>R: path y método exactos
        alt path inexistente
            R-->>V: 404 Problema sanitizado
        else método no permitido
            R-->>V: 405 Problema sanitizado
        else POST /api/calculos-iva
            R->>P: cuerpo y encabezados
            alt solicitud inválida
                P-->>V: 422 Problema sanitizado
            else solicitud válida
                P->>S: comando validado
                S->>D: calcular(neto, tasa)
                D-->>S: resultado
                S-->>V: 200 Resultado de cálculo
            end
        else GET /
            R-->>V: 200 Página HTML
        end
    end
```

### Request lifecycle and precedence

1. El middleware de contexto crea un UUID opaco y lo guarda antes de procesar la solicitud.
2. Si ocurre una falla no controlada antes de decidir el tamaño del cuerpo y la aplicación puede formar una respuesta, el handler final genera un identificador de correlación si aún no existe y devuelve `500 INTERNAL_SERVER_ERROR`. Este camino prevalece sobre toda clasificación posterior.
3. En ausencia de esa falla, el middleware global de tamaño rechaza un cuerpo de más de 1024 bytes con `413 REQUEST_BODY_TOO_LARGE`, sin delegar en el enrutamiento, la verificación del método ni el parser. Este paso aplica a toda ruta, incluso `GET /`, paths inexistentes y documentación desactivada. Una vez decidido el `413`, una falla no controlada posterior no sustituye esa respuesta.
4. Tras decidir que el cuerpo no supera 1024 bytes, cualquier falla no controlada antes de enviar la línea de estado y los encabezados de una respuesta se traduce en `500 INTERNAL_SERVER_ERROR` y prevalece sobre el resultado pendiente. Si la falla ocurre después de ese inicio, la aplicación no intenta sustituir la respuesta por un `500` y cierra la conexión sin completar el cuerpo. El handler final construye el Problema sanitizado, conserva el identificador de correlación y elimina encabezados CORS. Por ello, las salidas `200`, `404`, `405` y `422` se condicionan a que no ocurra una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta (`REQ-01.1` a `REQ-01.5`, `REQ-01.7`, `REQ-01.8`, `REQ-02.1` y `REQ-03.1`).
5. Si no ocurre una falla no controlada, un clasificador previo al router comprueba el path exacto. Con cuerpo dentro del límite, un path distinto de `/` o `/api/calculos-iva` devuelve `404 ROUTE_NOT_FOUND`; no hay redirección `307`.
6. El clasificador comprueba el método. `GET` es el único método para `/`; `POST` es el único método para `/api/calculos-iva`. Cualquier otro método, incluido `OPTIONS`, devuelve `405 METHOD_NOT_ALLOWED`.
7. Solo el `POST` exacto de la API verifica ausencia de query, un único `Content-Type` cuyo valor completo coincide byte a byte con `application/json`, sin parámetros, espacios ni diferencias de mayúsculas, JSON, claves duplicadas y esquema de Solicitud de cálculo válida. Los errores de decodificación UTF-8, JSON malformado, anidamiento JSON excesivo y conversión o validación de `Decimal` son condiciones controladas de Solicitud de cálculo inválida y devuelven `422 INVALID_CALCULATION_REQUEST`; toda excepción restante no mapeada a `404`, `405`, `413` o `422` es una falla no controlada.
8. El servicio calcula y entrega el Resultado de cálculo con `200`; `GET /` entrega la Página de cálculo con `200` y HTML UTF-8. Cada activación del control de consulta emite exactamente un `POST /api/calculos-iva`, sin query y con un único `Content-Type: application/json`; el objeto JSON transmite `input.value` y `select.value` literalmente, incluso si la API los rechazará. Con un `200`, asigna `iva` y `total` a `#iva.textContent` y `#total.textContent` y vacía `#error-calculo.textContent`; con otro estado o una falla de red, vacía ambos y asigna exactamente `No se pudo calcular el IVA.` a `#error-calculo.textContent`.

No hay autenticación, autorización, idempotencia, persistencia, control de concurrencia ni CORS porque las decisiones de demo los excluyen o desactivan expresamente.

## Components and Interfaces

| Capa | Archivo | Acción | Responsabilidad | Requisitos |
| --- | --- | :---: | --- | --- |
| Shared | `src/demo_iva/app.py` | MOD | Configurar rutas exactas, desactivar documentación y redirecciones, registrar middleware, router, página y handlers. | REQ-01.6, REQ-01.8, REQ-01.9, REQ-02.1, REQ-03.1 a REQ-03.5 |
| Shared web | `src/demo_iva/shared/web/problem_details.py` | NEW | Construir Problemas sanitizados de conjunto cerrado, con media type y correlación. | REQ-01.6 a REQ-01.8, REQ-03.1 a REQ-03.5 |
| Shared web | `src/demo_iva/shared/web/context.py` | NEW | Generar y asociar el Identificador de correlación de cada respuesta. | REQ-03.3 |
| Shared web | `src/demo_iva/shared/web/body_limit.py` | NEW | Aplicar el límite global de 1024 bytes antes de ruta, método y validación. | REQ-01.6, REQ-03.4, REQ-03.5 |
| Composition | `src/demo_iva/wiring.py` | MOD | Construir el servicio de cálculo por solicitud para el router. | REQ-01.3 |
| Module domain | `src/demo_iva/modules/calculo_iva/domain/calculator.py` | NEW | Tipos inmutables y cálculo puro con `Decimal`. | REQ-01.1, REQ-01.2 |
| Module application | `src/demo_iva/modules/calculo_iva/application/service.py` | NEW | Convertir el resultado de dominio en DTO de salida. | REQ-01.1 a REQ-01.5 |
| Module application | `src/demo_iva/modules/calculo_iva/application/dto.py` | NEW | DTO de Resultado de cálculo sin tablas SQL. | REQ-01.3 a REQ-01.5 |
| Module presentation | `src/demo_iva/modules/calculo_iva/presentation/schemas.py` | NEW | Validar los strings admitidos sin normalizarlos. | REQ-01.7 |
| Module presentation | `src/demo_iva/modules/calculo_iva/presentation/router.py` | NEW | Clasificar método, leer entrada limitada, detectar duplicados, invocar el servicio y responder JSON. | REQ-01.3 a REQ-01.9 |
| Module presentation | `src/demo_iva/modules/calculo_iva/presentation/page.py` | NEW | Entregar HTML, CSS y JavaScript propios de la Página de cálculo, incluido el camino de éxito y el de error. | REQ-02.1 a REQ-02.9 |
| Tests | `tests/unit/test_calculo_iva_service.py` | NEW | Ejemplos de dominio, redondeos y DTO. | REQ-01.1, REQ-01.2 |
| Tests | `tests/properties/test_calculo_iva_pbt.py` | NEW | Propiedad `PROP-01` con Hypothesis. | REQ-01.1, REQ-01.2 |
| Tests | `tests/integration/test_calculo_iva_api.py` | NEW | Contrato API, precedencia global, errores, CORS, rutas y correlación. | REQ-01.3 a REQ-01.9, REQ-03.1 a REQ-03.5 |
| Tests | `tests/integration/test_calculo_iva_page.py` | NEW | Inspección estática trazable del contrato HTML y JavaScript de la Página. | REQ-02.1 a REQ-02.9 |

### Domain and application interfaces

```python
from dataclasses import dataclass
from decimal import Decimal
from typing import Literal

TasaPermitida = Literal["21", "10.5", "27"]

@dataclass(frozen=True)
class ResultadoCalculo:
    neto: Decimal
    tasa: TasaPermitida
    iva: Decimal
    total: Decimal

@dataclass(frozen=True)
class ResultadoCalculoDTO:
    neto: str
    tasa: TasaPermitida
    iva: str
    total: str

def calcular_iva(neto: Decimal, tasa: TasaPermitida) -> ResultadoCalculo: ...
def calcular(neto: Decimal, tasa: TasaPermitida) -> ResultadoCalculoDTO: ...
```

`calcular_iva` cuantiza solo el IVA a dos decimales mediante `ROUND_HALF_UP`, calcula Total al sumar el Neto y el IVA cuantizado, y no usa reloj, base de datos ni transacciones. `calcular` formatea `neto`, `iva` y `total` con exactamente dos decimales, preserva `tasa` como string permitido y construye el DTO de cuatro miembros.

## Data Models

### API contract

Una solicitud válida conserva el texto recibido. La expresión regular permite `"100"`, `"100.0"`, `"100.00"` y `"0.10"`; esos valores se convierten a `Decimal` solo después de validar el string completo. El parser permite el blanco insignificante de JSON, por ejemplo:

```http
POST /api/calculos-iva
Content-Type: application/json

{ "neto": "100.0", "tasa": "21" }
```

La respuesta exitosa contiene exclusivamente:

```json
{
  "neto": "100.00",
  "tasa": "21",
  "iva": "21.00",
  "total": "121.00"
}
```

La respuesta correcta lleva `200`, `Content-Type: application/json` y `X-Correlation-ID`. Su miembro `neto` es el valor de `neto` de la solicitud, formateado con dos decimales, y su miembro `tasa` es idéntico al string `tasa` de la solicitud. Para `10.5`, `tasa` queda como el string `"10.5"`; los demás importes no usan signo, separador de miles ni notación exponencial.

Trazabilidad explícita del resultado: `REQ-01.1`, `REQ-01.2`, `REQ-01.3`, `REQ-01.4` y `REQ-01.5`.

### Problem contract

Los errores definidos generados por la aplicación usan `application/problem+json` y exactamente cinco miembros. El handler nunca serializa `detail`, excepciones, valores recibidos ni datos de la solicitud. Cada Problema generado por la aplicación incluye el mismo UUID de `X-Correlation-ID` en `correlation_id`. Un `X-Correlation-ID` enviado por el cliente no se reutiliza. Las respuestas de protocolo emitidas por el servidor HTTP antes de invocar la aplicación quedan fuera de este contrato.

| Estado | Código | `type` | `title` |
| :---: | --- | --- | --- |
| 413 | `REQUEST_BODY_TOO_LARGE` | `https://demo-iva/errors/request-body-too-large` | `Request body too large` |
| 422 | `INVALID_CALCULATION_REQUEST` | `https://demo-iva/errors/invalid-calculation-request` | `Invalid calculation request` |
| 404 | `ROUTE_NOT_FOUND` | `https://demo-iva/errors/route-not-found` | `Route not found` |
| 405 | `METHOD_NOT_ALLOWED` | `https://demo-iva/errors/method-not-allowed` | `Method not allowed` |
| 500 | `INTERNAL_SERVER_ERROR` | `https://demo-iva/errors/internal-server-error` | `Internal server error` |

### Page contract

`GET /` responde un documento HTML autónomo con `Content-Type: text/html; charset=utf-8`, sin recursos externos ni paso de build. Incluye un `input` de texto para Neto, un `select` con exactamente `21`, `10.5` y `27`, un botón de cálculo y los elementos `#iva`, `#total` y `#error-calculo`. En cada activación del control de consulta, el script envía exactamente una solicitud `POST` a `/api/calculos-iva`, sin query y con exactamente un encabezado `Content-Type: application/json`; el cuerpo es un objeto JSON con `neto` igual a `input.value` y `tasa` igual a `select.value`, sin `trim`, sin parsear a número y sin reemplazar comas, incluso cuando esos valores no formen una Solicitud de cálculo válida. Tras un resultado `200`, asigna los strings `iva` y `total` recibidos a `#iva.textContent` y `#total.textContent` y vacía `#error-calculo.textContent`. Ante una respuesta de API distinta de `200` o una falla de red, vacía `#iva.textContent` y `#total.textContent` y asigna exactamente `No se pudo calcular el IVA.` a `#error-calculo.textContent`. No usa `innerHTML`, `outerHTML`, `insertAdjacentHTML` ni `document.write`.

Trazabilidad de este contrato: `REQ-02.1`, `REQ-02.2`, `REQ-02.3`, `REQ-02.4`, `REQ-02.5`, `REQ-02.6`, `REQ-02.7`, `REQ-02.8` y `REQ-02.9`.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

La reflexión de propiedades consolida `REQ-01.1` y `REQ-01.2`: el modelo de centavos verifica tanto el redondeo del IVA como el invariante del Total para la misma entrada. Una propiedad separada de Total sería redundante.

### Property 1: Resultado equivalente al modelo entero de centavos (`PROP-01`)

| ID | Tipo | Requisitos | Enunciado universal | Estrategia |
| --- | --- | --- | --- | --- |
| **`PROP-01`** | Equivalencia con modelo de referencia | `REQ-01.1`, `REQ-01.2` | For all Netos válidos representados por enteros de 1 a 100000000 centavos, ambos inclusive, y para toda Tasa permitida, el cálculo de dominio produce un IVA y un Total que coinciden con un modelo de referencia independiente: el IVA en centavos es `(neto_centavos × tasa_en_puntos_base + 5000) // 10000` y el Total en centavos es `neto_centavos + iva_centavos`. | Hypothesis genera el rango completo y combina ejemplos explícitos y una familia de empates de redondeo para cada Tasa. El oráculo vive en el test, no importa fórmula ni constantes de producción, y verifica al menos 200 casos en perfil `ci` y 500 en perfil `gate`. |

**Validates: Requirements 1.1, 1.2**

Trazabilidad: `REQ-01.1`, `REQ-01.2`.

## Error Handling

El middleware y los handlers convierten exclusivamente las condiciones definidas en `413`, `404`, `405`, `422` y `500` del contrato de respuestas generadas por la aplicación. Las respuestas de protocolo emitidas por el servidor HTTP antes de invocar la aplicación quedan fuera de alcance. Si ocurre una falla no controlada antes de decidir el tamaño del cuerpo y la aplicación puede formar una respuesta, responde `500`. En ausencia de esa falla, el `413` prevalece en toda ruta y método, y no se sustituye después de estar decidido. Tras decidir que el cuerpo no supera 1024 bytes, una falla no controlada anterior al envío de la línea de estado y los encabezados prevalece sobre todo resultado pendiente y se traduce en `500`; una falla posterior al inicio cierra la conexión sin completar el cuerpo y no intenta sustituir la respuesta iniciada. Si no ocurre una falla no controlada, la ruta prevalece sobre el método, y el método prevalece sobre la validación de la API. No se expone documentación interactiva, OpenAPI ni `/health`.

Trazabilidad: `REQ-01.6`, `REQ-01.7`, `REQ-01.8`, `REQ-01.9`, `REQ-03.1`, `REQ-03.2`, `REQ-03.3`, `REQ-03.4` y `REQ-03.5`.

Los logs usan `logging` con `correlation_id`, sin cuerpos de solicitud, encabezados, tokens, PII, mensajes de parseo ni detalles de excepciones en las respuestas. Los encabezados de respuesta eliminan versiones de framework y servidor. El middleware de salida elimina cualquier encabezado CORS, incluso en los caminos de error.

## Testing Strategy

El desarrollo sigue TDD: contratos y pruebas RED, implementación mínima GREEN y refactor. Cada prueba incluye los marcadores de trazabilidad del proyecto, y los archivos unitarios y de propiedades tienen nombres distintos.

| Evidencia | Cobertura |
| --- | --- |
| Unit tests | Límites `0.01` y `1000000.00`, las tres Tasas, importes con cero, uno y dos decimales, redondeos de empate, Total y formateo de DTO. |
| Property test | `PROP-01` con Hypothesis, oráculo de centavos independiente, empates explícitos, perfil `ci` de 200 ejemplos y perfil `gate` de 500. |
| Integration tests de API | `200` para solicitudes válidas, incluidos `neto` formateado desde la entrada y `tasa` idéntica al string recibido; categorías de `422`, incluidos `Content-Type` con parámetros, espacios o diferencias de mayúsculas; `413` global antes de ruta/método; un `413` ya decidido que no se reemplaza por una falla posterior; `404` de rutas no exactas sin redirect; `405` y `OPTIONS`; CORS desactivado; contratos sanitizados de respuestas generadas por la aplicación; correlación; y fallo forzado antes y después de decidir un cuerpo dentro del límite y antes de enviar la línea de estado y encabezados para `500`; y documentación desactivada. |
| Integration tests del recurso de página | `GET /` con `200` y `Content-Type: text/html; charset=utf-8`. |
| Inspección estática del HTML y JavaScript de página | Controles requeridos, tasas cerradas, ausencia de recursos externos, una solicitud `POST` exacta a `/api/calculos-iva` sin query y con un único `Content-Type: application/json` por activación, y un objeto JSON con `neto === input.value` y `tasa === select.value` sin normalización. Verifica asignaciones de éxito con `textContent`, incluido el vaciado de `#error-calculo`, y el vaciado de resultados más el mensaje constante de error ante estado distinto de `200` o Falla de red. Cada aserción se traza a `REQ-02.2` a `REQ-02.9`; esta evidencia no ejecuta JavaScript. |
| Verificación manual de demo | Se observa en navegador la conducta definida por `REQ-02.1` a `REQ-02.9`. Es una comprobación manual de demo, sin nuevas dependencias y fuera de la suite automatizada. |

Cada test de Problema sanitizado inserta marcadores en path, query, encabezados o cuerpo y comprueba que ningún marcador aparece en cuerpo ni encabezados de respuesta. Los tests de correlación comprueban el encabezado en `200`, `404`, `405`, `413`, `422` y `500`, su correspondencia con el cuerpo de error y que un valor entrante se ignora.
