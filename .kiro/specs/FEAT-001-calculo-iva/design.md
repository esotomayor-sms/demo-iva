# Diseño Técnico y Propiedades de Correctitud (`design.md`) — `FEAT-001`

> **Trazado a**: [requirements.md](./requirements.md)  
> **Gobernado por**: `product.md`, `structure.md`, `tech.md`, `security-policies.md` y `testing-tdd.md`

## Overview

### Key Decisions

La Feature añade un cálculo puro de IVA y lo expone por una API pública y una única página HTML, ambos en la misma aplicación FastAPI. No crea tablas, sesiones de base de datos ni datos persistidos.

Decisiones:

- El dominio opera solo con `Decimal`; la presentación intercambia strings decimales canónicos para no aceptar ni devolver `float`.
- La API es `POST /api/calculos-iva`. El navegador usa esa API mediante `fetch` y escribe el resultado solo con `textContent`.
- Una capa de límite de cuerpo rechaza más de 1 KiB con `413` antes de leer, analizar o validar JSON.
- Un lector JSON explícito detecta miembros duplicados mediante `object_pairs_hook`; Pydantic v2 con `strict=True` y `extra="forbid"` completa la validación estructural.
- Los errores se construyen desde clases internas sin valores de entrada. Los handlers devuelven siempre el Problema sanitizado definido en requisitos.
- La app se crea con `docs_url=None`, `redoc_url=None` y `openapi_url=None`; no se expone documentación interactiva.

## Architecture

La Feature sigue la separación de capas del proyecto. El dominio no depende de FastAPI, SQLAlchemy ni de la presentación. No se crea capa de infraestructura porque el cálculo no requiere persistencia.

```mermaid
sequenceDiagram
    actor V as Visitante
    participant UI as Página GET /
    participant API as Router POST /api/calculos-iva
    participant Parser as Validador de entrada
    participant Service as Servicio de aplicación
    participant Domain as Dominio Decimal

    V->>UI: GET /
    UI-->>V: HTML, CSS y JavaScript propios
    V->>UI: Neto y Tasa válidos
    UI->>API: JSON canónico con fetch
    API->>Parser: Verifica tamaño, Content-Type, query y JSON
    Parser->>Service: Comando validado
    Service->>Domain: calcular(neto, tasa)
    Domain-->>Service: Resultado de cálculo
    Service-->>API: DTO canónico
    API-->>UI: 200 JSON
    UI-->>V: IVA y Total mediante textContent
```

### Request lifecycle and precedence

1. El middleware de correlación crea un UUID opaco y lo coloca en el estado de la solicitud antes de cualquier respuesta de la Feature.
2. El middleware de límite de cuerpo detiene la lectura al superar 1 KiB y responde `413` con `REQUEST_BODY_TOO_LARGE`.
3. El router comprueba método y ruta. Los errores `404` y `405` se transforman en Problemas sanitizados.
4. Para la ruta de cálculo, el adaptador rechaza query, `Content-Type` ausente, distinto o repetido; analiza JSON y detecta claves repetidas.
5. El esquema estricto valida los dos strings y el servicio devuelve el resultado. Toda falla desde el paso 4 devuelve `422` con `INVALID_CALCULATION_REQUEST`.

No hay paso de autenticación, autorización, idempotencia, persistencia ni control de concurrencia porque el producto de demostración los excluye expresamente.

## Components and Interfaces

| Capa | Archivo | Acción | Responsabilidad | Requisitos |
| --- | --- | :---: | --- | --- |
| Shared | `src/demo_iva/app.py` | MOD | Registrar middleware, handlers, router y la página; desactivar documentación. | REQ-01.3, REQ-02.1 |
| Shared web | `src/demo_iva/shared/web/problem_details.py` | NEW | Construir Problemas sanitizados y agregar `X-Correlation-ID`. | REQ-01.3 |
| Module domain | `src/demo_iva/modules/calculo_iva/domain/calculator.py` | NEW | Tipos inmutables y cálculo puro con `Decimal`. | REQ-01.1 |
| Module application | `src/demo_iva/modules/calculo_iva/application/service.py` | NEW | Convertir el resultado de dominio en DTO de salida. | REQ-01.1, REQ-01.2 |
| Module application | `src/demo_iva/modules/calculo_iva/application/dto.py` | NEW | DTO de Resultado de cálculo sin tablas SQL. | REQ-01.2 |
| Module presentation | `src/demo_iva/modules/calculo_iva/presentation/schemas.py` | NEW | Validar los strings canónicos con Pydantic v2 estricto. | REQ-01.3 |
| Module presentation | `src/demo_iva/modules/calculo_iva/presentation/router.py` | NEW | Leer entrada limitada, detectar duplicados, invocar servicio y responder JSON. | REQ-01.2, REQ-01.3 |
| Module presentation | `src/demo_iva/modules/calculo_iva/presentation/page.py` | NEW | Entregar HTML, CSS y JavaScript propios de la Página de cálculo. | REQ-02.1, REQ-02.2 |
| Tests | `tests/unit/test_calculo_iva_service.py` | NEW | Ejemplos de dominio y servicio. | REQ-01.1 |
| Tests | `tests/properties/test_calculo_iva_pbt.py` | NEW | Propiedad `PROP-01` con Hypothesis. | REQ-01.1 |
| Tests | `tests/integration/test_calculo_iva_api.py` | NEW | Contrato API, errores sanitizados y página. | REQ-01.2, REQ-01.3, REQ-02.1 |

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

`calcular_iva` cuantiza únicamente el IVA a dos decimales mediante `ROUND_HALF_UP`, calcula el Total como la suma del Neto y el IVA cuantizado, y formatea importes de salida con exactamente dos decimales. La aplicación no llama al reloj, no escribe base de datos y no abre transacciones.

## Data Models

### API Contract

### Valid request

```http
POST /api/calculos-iva
Content-Type: application/json

{"neto":"100.00","tasa":"21"}
```

El cuerpo debe tener como máximo 1024 bytes y ningún query parameter. El parser conserva pares JSON al leerlos y rechaza un miembro repetido antes de construir el esquema Pydantic. El esquema acepta solo un objeto con `neto` y `tasa`; `neto` verifica la expresión regular completa definida en requisitos con `re.fullmatch` y se convierte luego a `Decimal`.

### Successful response

```json
{
  "neto": "100.00",
  "tasa": "21",
  "iva": "21.00",
  "total": "121.00"
}
```

La respuesta correcta lleva `200`, `Content-Type: application/json` y `X-Correlation-ID`. Para `10.5`, `tasa` se conserva como el string `"10.5"`.

### Page contract

`GET /` responde `200` con un documento HTML autónomo, sin recursos externos ni paso de build. Incluye un campo para Neto, un selector limitado a las tres Tasas y un control para solicitar el cálculo. El script serializa los valores como strings JSON canónicos, llama a la API y asigna los resultados `iva` y `total` con `element.textContent`. Los mensajes de error en la página son genéricos y no reutilizan texto recibido.

## Error Handling

### Security

| Situación | Estado | `code` | Respuesta |
| --- | :---: | --- | --- |
| Cuerpo mayor que 1 KiB | 413 | `REQUEST_BODY_TOO_LARGE` | Problema sanitizado. |
| JSON, query, encabezados o campos fuera de contrato | 422 | `INVALID_CALCULATION_REQUEST` | Problema sanitizado. |
| Ruta inexistente, incluidas `/docs`, `/openapi.json` y `/health` | 404 | `ROUTE_NOT_FOUND` | Problema sanitizado. |
| Método no permitido en ruta existente | 405 | `METHOD_NOT_ALLOWED` | Problema sanitizado. |
| Falla no controlada | 500 | `INTERNAL_SERVER_ERROR` | Problema sanitizado sin detalle interno. |

Los handlers de excepciones no usan los detalles de Pydantic ni mensajes de parseo en la respuesta. Los logs usan `logging` y el `correlation_id`, sin registrar cuerpos, `Authorization`, tokens, valores de entrada ni PII. Los encabezados de respuesta no deben revelar versiones de framework, dependencias ni servidor. La Feature no hace llamadas salientes, no usa cookies, no guarda secretos y no requiere autenticación.

## Testing Strategy

El desarrollo sigue TDD: primero interfaces y pruebas RED, después la implementación mínima y finalmente refactor. Cada archivo incluye los marcadores y comentarios de trazabilidad establecidos por el proyecto.

| Evidencia | Cobertura |
| --- | --- |
| Unit tests | Casos de centavos, límites `0.01` y `1000000.00`, las tres Tasas y formateo canónico. |
| Property test | `PROP-01` con Hypothesis, perfil `ci` de 200 ejemplos como mínimo y perfil `gate` de 500. |
| Integration tests | `200` y cuerpo canónico; cada categoría de Solicitud inválida; `413` antes de parseo; `404`, `405`; error sin reflexión; `X-Correlation-ID`; documentación desactivada. |
| Manual demo | En navegador, introducir Neto, elegir Tasa y confirmar que IVA y Total aparecen mediante la Página de cálculo. |

Las pruebas de entrada inválida incluyen cuerpo ausente, JSON malformado, no objeto, clave faltante, extra y repetida, tipos no string, valores con espacios o Unicode, rangos inválidos, tasa no permitida, query, `Content-Type` repetido y tamaño excedido. Los tests de respuestas de error verifican que un marcador enviado por el cliente no se repite en el cuerpo, título, código ni encabezados.

## Correctness Properties

### Property 1: Equivalencia con un modelo entero de centavos (`PROP-01`)

| ID | Tipo | Requisitos | Enunciado universal | Estrategia |
| --- | --- | --- | --- | --- |
| **`PROP-01`** | Equivalencia con modelo de referencia | `REQ-01.1` | Para todo Neto válido representado por un número entero de centavos entre `1` y `100000000`, y para toda Tasa permitida, `calcular_iva` devuelve IVA y Total que coinciden con un modelo de referencia independiente que calcula el IVA en centavos como `(neto_centavos × tasa_en_puntos_base + 5000) // 10000` y el Total como `neto_centavos + iva_centavos`. | Hypothesis genera el importe como entero de centavos y la tasa desde la enumeración cerrada; ejecuta al menos 200 ejemplos en CI y 500 en Gate. El test no importa la fórmula ni constantes de producción. |

**Validates: Requirements 1.1**

Trazabilidad: `REQ-01.1`.

No se define propiedad para REQ-01.2, REQ-01.3, REQ-02.1 ni REQ-02.2: son, respectivamente, contrato HTTP de ejemplo, categorías finitas de rechazo, entrega de contenido estático y verificación manual de renderizado en navegador.
