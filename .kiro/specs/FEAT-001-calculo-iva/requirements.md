# Requirements Document

> **Feature**: `FEAT-001` — Cálculo de IVA  
> **Versión**: `1.4.3`
> **Talla**: `XS` (1 SP)  
> **Estado Gate 1 (Analyze Requirements)**: `PENDIENTE`

## Introduction

El Sistema de cálculo de IVA permite a un Visitante obtener el IVA y el Total de un Importe neto sin hacer cálculos manuales. La Feature ofrece el mismo cálculo público desde una página web y una API, sin persistir datos, usuarios ni historial.

- **Objetivo de negocio**: mostrar un Total que siempre sea igual al Neto más el IVA, al centavo.
- **Actor**: Visitante anónimo.
- **Dependencias**: ninguna.
- **Fuera de alcance**: autenticación, autorización, JWT, roles, idempotencia, trazabilidad por actor, persistencia, historial, usuarios, cookies, monedas, tasas configurables, límites de concurrencia, peticiones salientes, documentación interactiva, rutas de salud y las respuestas de protocolo que el servidor HTTP genera antes de invocar la aplicación, por ejemplo ante una solicitud HTTP malformada o encabezados inválidos.

## Glossary

- **Sistema de cálculo de IVA**: la aplicación pública que expone la Página de cálculo y la API de cálculo.
- **Visitante**: persona anónima que usa el Sistema de cálculo de IVA.
- **Página de cálculo**: recurso público de ruta exacta `GET /`, servido por el Sistema de cálculo de IVA, con un campo de Neto, un selector de Tasa, un control de consulta y los elementos `#iva`, `#total` y `#error-calculo` para resultados y errores.
- **API de cálculo**: recurso público de ruta exacta `POST /api/calculos-iva`; no admite parámetros de query.
- **Ruta exacta**: un path que coincide byte a byte con `/` o `/api/calculos-iva`, sin barra final adicional, cambios de mayúsculas ni barras duplicadas. La query no forma parte del path.
- **Solicitud de cálculo válida**: una solicitud `POST` a la API de cálculo cuyo cuerpo tiene como máximo 1024 bytes, usa exactamente un encabezado `Content-Type` cuyo valor completo coincide byte a byte con `application/json`, sin parámetros, espacios ni diferencias de mayúsculas, no contiene query y contiene un objeto JSON con los miembros `neto` y `tasa`, cada uno exactamente una vez y sin miembros adicionales. El valor de `neto` es un string ASCII que coincide por completo con `(?:0|[1-9][0-9]{0,6})(?:\.[0-9]{1,2})?`, representa un Decimal mayor que cero y menor o igual que `1000000.00`. El valor de `tasa` es exactamente uno de los strings `21`, `10.5` o `27`. Los espacios JSON entre tokens están permitidos; los espacios dentro de los valores de `neto` o `tasa` vuelven inválida la solicitud. La expresión regular es la definición completa del formato de `neto`: se aceptan cero, uno o dos decimales y no se normaliza el valor antes de validarlo.
- **Solicitud de cálculo inválida**: una solicitud `POST` dirigida a la API de cálculo, de tamaño no superior a 1024 bytes, que no es una Solicitud de cálculo válida, incluidos un cuerpo ausente, que no es un objeto JSON, JSON malformado, un miembro faltante, adicional o repetido, tipo no string, caracteres fuera de ASCII, espacios dentro de valores, un formato que no coincide por completo con la expresión regular, un valor fuera de rango, una Tasa no permitida, un encabezado `Content-Type` ausente, repetido o cuyo valor completo no coincide byte a byte con `application/json`, incluidos parámetros, espacios o diferencias de mayúsculas, o cualquier parámetro de query, vacío o repetido.
- **Neto**: el Decimal de `neto`, expresado en la respuesta correcta con dos decimales.
- **Tasa**: la alícuota de IVA seleccionada, expresada en porcentaje y limitada a `21`, `10.5` o `27`.
- **IVA**: `Neto × Tasa / 100`, redondeado a dos decimales con la regla mitad hacia arriba.
- **Total**: `Neto + IVA`, expresado con dos decimales.
- **Resultado de cálculo**: objeto JSON con exactamente los strings `neto`, `tasa`, `iva` y `total`. `neto`, `iva` y `total` coinciden por completo con `(?:0|[1-9][0-9]*)\.[0-9]{2}`; `neto` es igual al Neto recibido, formateado con dos decimales, y `tasa` es idéntica al string de Tasa recibido. `iva` y `total` se determinan según `REQ-01.1` y `REQ-01.2`.
- **Problema sanitizado**: objeto JSON con exactamente los miembros `type`, `title`, `status`, `code` y `correlation_id`, entregado por la aplicación con `Content-Type: application/problem+json`. El conjunto de valores constantes es: `413`/`REQUEST_BODY_TOO_LARGE`/`https://demo-iva/errors/request-body-too-large`/`Request body too large`; `422`/`INVALID_CALCULATION_REQUEST`/`https://demo-iva/errors/invalid-calculation-request`/`Invalid calculation request`; `404`/`ROUTE_NOT_FOUND`/`https://demo-iva/errors/route-not-found`/`Route not found`; `405`/`METHOD_NOT_ALLOWED`/`https://demo-iva/errors/method-not-allowed`/`Method not allowed`; y `500`/`INTERNAL_SERVER_ERROR`/`https://demo-iva/errors/internal-server-error`/`Internal server error`. No incluye `detail`, `instance` ni ningún dato de la solicitud, incluidos path, método, query, encabezados, cuerpo, valores, nombres de miembros o detalles internos.
- **Identificador de correlación**: UUID opaco nuevo generado por el Sistema de cálculo de IVA para cada respuesta generada por la aplicación. Todas las respuestas generadas por la aplicación incluyen el identificador en `X-Correlation-ID`; los Problemas sanitizados generados por la aplicación lo incluyen además en `correlation_id`. El Sistema ignora cualquier `X-Correlation-ID` entrante.
- **Inicio del envío de una respuesta**: el momento en que la aplicación envía la línea de estado y los encabezados HTTP. La expresión «antes de enviar la respuesta» significa antes de este momento. Si una Falla no controlada ocurre después de iniciar el envío, el Sistema no intenta reemplazar la respuesta iniciada por un `500` y cierra la conexión sin completar el cuerpo.
- **Falla de red**: rechazo de la operación de red que la Página de cálculo usa para solicitar la API de cálculo, antes de recibir una respuesta HTTP.
- **Falla no controlada**: toda excepción restante que el Sistema de cálculo de IVA no mapea a una respuesta `404`, `405`, `413` o `422`. Los errores de decodificación UTF-8, JSON malformado, anidamiento JSON excesivo y conversión o validación de `Decimal` son condiciones controladas de una Solicitud de cálculo inválida y reciben `422` con el Problema sanitizado `INVALID_CALCULATION_REQUEST`.
- **Precedencia de solicitud**: para toda solicitud que alcanza la aplicación, si ocurre una falla no controlada antes de decidir el tamaño del cuerpo y el Sistema puede formar una respuesta, devuelve `500` con un Problema sanitizado. En ausencia de esa falla, el Sistema evalúa primero si el cuerpo supera 1024 bytes y devuelve `413` con un Problema sanitizado. Una vez decidido ese `413`, ninguna falla posterior lo reemplaza. Si el cuerpo no supera el límite, una falla no controlada posterior a esa decisión y anterior al Inicio del envío de una respuesta devuelve `500` con un Problema sanitizado y prevalece sobre cualquier resultado pendiente. Si no ocurre una falla no controlada, el Sistema evalúa la Ruta exacta y el método antes de evaluar la Solicitud de cálculo válida. Una ruta inexistente devuelve `404`; un método no permitido sobre una Ruta exacta devuelve `405`; solo `POST /api/calculos-iva` llega a la validación de Solicitud de cálculo válida o inválida.
- **CORS desactivado**: el Sistema de cálculo de IVA no emite encabezados `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers` ni `Access-Control-Allow-Credentials`; `OPTIONS` se trata como método no permitido en las Rutas exactas.

## Requirements

### Requirement 1: Cálculo de IVA por API

**User Story:** Como Visitante, quiero solicitar por API el IVA y el Total de un Neto con una Tasa permitida, para usar el resultado exacto al centavo en otra interfaz del mismo origen.

#### Acceptance Criteria

- **`REQ-01.1`**: WHEN la API de cálculo recibe una Solicitud de cálculo válida y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THE Sistema de cálculo de IVA SHALL responder un Resultado de cálculo cuyo miembro `iva` es igual a Neto por Tasa dividido por 100, redondeado a dos decimales con mitad hacia arriba. (1. Criterio de aceptación.)
- **`REQ-01.2`**: WHEN la API de cálculo recibe una Solicitud de cálculo válida y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THE Sistema de cálculo de IVA SHALL responder un Resultado de cálculo cuyo miembro `total` es igual a la suma exacta de los miembros `neto` e `iva` de la misma respuesta. (2. Criterio de aceptación.)
- **`REQ-01.3`**: WHEN la API de cálculo recibe una Solicitud de cálculo válida y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THE Sistema de cálculo de IVA SHALL responder `200` con un Resultado de cálculo. (3. Criterio de aceptación.)
- **`REQ-01.4`**: WHEN la API de cálculo recibe una Solicitud de cálculo válida y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THE Sistema de cálculo de IVA SHALL responder un Resultado de cálculo cuyo miembro `neto` es igual al Neto recibido, formateado con dos decimales. (4. Criterio de aceptación.)
- **`REQ-01.5`**: WHEN la API de cálculo recibe una Solicitud de cálculo válida y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THE Sistema de cálculo de IVA SHALL responder un Resultado de cálculo cuyo miembro `tasa` es idéntico al string de Tasa recibido. (5. Criterio de aceptación.)
- **`REQ-01.6`**: IF no ocurre una falla no controlada antes de decidir el tamaño del cuerpo y cualquier solicitud dirigida al Sistema de cálculo de IVA tiene un cuerpo de más de 1024 bytes, THEN THE Sistema de cálculo de IVA SHALL responder `413` con el Problema sanitizado `REQUEST_BODY_TOO_LARGE` antes de evaluar Ruta exacta, método o contenido. (6. Criterio de aceptación.)
- **`REQ-01.7`**: IF `POST /api/calculos-iva` recibe una Solicitud de cálculo inválida y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THEN THE Sistema de cálculo de IVA SHALL responder `422` con el Problema sanitizado `INVALID_CALCULATION_REQUEST`. (7. Criterio de aceptación.)
- **`REQ-01.8`**: IF una solicitud cuyo cuerpo no supera 1024 bytes usa un método distinto del permitido sobre una Ruta exacta y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THEN THE Sistema de cálculo de IVA SHALL responder `405` con el Problema sanitizado `METHOD_NOT_ALLOWED`. (8. Criterio de aceptación.)
- **`REQ-01.9`**: WHERE una solicitud contiene un encabezado `Origin`, THE Sistema de cálculo de IVA SHALL responder sin encabezados CORS y tratar `OPTIONS` según `REQ-01.8`. (9. Criterio de aceptación.)

### Requirement 2: Página pública de cálculo

**User Story:** Como Visitante, quiero calcular IVA desde una página web, para ver el IVA y el Total sin calcularlos manualmente.

#### Acceptance Criteria

- **`REQ-02.1`**: WHEN `GET /` recibe un cuerpo de como máximo 1024 bytes y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THE Sistema de cálculo de IVA SHALL responder `200` con la Página de cálculo y `Content-Type: text/html; charset=utf-8`. (1. Criterio de aceptación.)
- **`REQ-02.2`**: WHEN un Visitante activa el control de consulta de la Página de cálculo, THE Sistema de cálculo de IVA SHALL enviar exactamente una solicitud `POST` a la Ruta exacta `/api/calculos-iva`, sin query, con exactamente un encabezado `Content-Type` cuyo valor es `application/json` y con un objeto JSON. (2. Criterio de aceptación.)
- **`REQ-02.3`**: WHEN un Visitante activa el control de consulta de la Página de cálculo, THE Sistema de cálculo de IVA SHALL asignar al miembro `neto` del objeto JSON enviado el valor exacto de `input.value`. (3. Criterio de aceptación.)
- **`REQ-02.4`**: WHEN un Visitante activa el control de consulta de la Página de cálculo, THE Sistema de cálculo de IVA SHALL asignar al miembro `tasa` del objeto JSON enviado el valor exacto de `select.value`. (4. Criterio de aceptación.)
- **`REQ-02.5`**: WHEN la Página de cálculo recibe un Resultado de cálculo con estado `200`, THE Sistema de cálculo de IVA SHALL asignar el string `iva` recibido a `#iva.textContent`. (5. Criterio de aceptación.)
- **`REQ-02.6`**: WHEN la Página de cálculo recibe un Resultado de cálculo con estado `200`, THE Sistema de cálculo de IVA SHALL asignar el string `total` recibido a `#total.textContent`. (6. Criterio de aceptación.)
- **`REQ-02.7`**: IF la Página de cálculo recibe de la API de cálculo un estado distinto de `200` o detecta una Falla de red, THEN THE Sistema de cálculo de IVA SHALL vaciar `#iva.textContent` y `#total.textContent`. (7. Criterio de aceptación.)
- **`REQ-02.8`**: IF la Página de cálculo recibe de la API de cálculo un estado distinto de `200` o detecta una Falla de red, THEN THE Sistema de cálculo de IVA SHALL asignar exactamente `No se pudo calcular el IVA.` a `#error-calculo.textContent`. (8. Criterio de aceptación.)
- **`REQ-02.9`**: WHEN la Página de cálculo recibe un Resultado de cálculo con estado `200`, THE Sistema de cálculo de IVA SHALL asignar el string vacío a `#error-calculo.textContent`. (9. Criterio de aceptación.)

### Requirement 3: Rutas y errores públicos

**User Story:** Como Visitante, quiero recibir respuestas públicas predecibles ante rutas o errores inválidos, para que la interfaz no exponga datos de solicitud ni detalles internos.

#### Acceptance Criteria

- **`REQ-03.1`**: IF una solicitud cuyo cuerpo no supera 1024 bytes usa un path que no es una Ruta exacta y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir que el cuerpo no supera 1024 bytes y antes de enviar la respuesta, THEN THE Sistema de cálculo de IVA SHALL responder `404` con el Problema sanitizado `ROUTE_NOT_FOUND`. (1. Criterio de aceptación.)
- **`REQ-03.2`**: IF ocurre una falla no controlada después de que el Sistema de cálculo de IVA decide que el cuerpo no supera 1024 bytes y antes de iniciar el envío de una respuesta, THEN THE Sistema de cálculo de IVA SHALL responder `500` con el Problema sanitizado `INTERNAL_SERVER_ERROR` en lugar de cualquier respuesta pendiente. (2. Criterio de aceptación.)
- **`REQ-03.3`**: THE Sistema de cálculo de IVA SHALL incluir un Identificador de correlación en cada respuesta generada por la aplicación. (3. Criterio de aceptación.)
- **`REQ-03.4`**: IF ocurre una falla no controlada antes de que el Sistema de cálculo de IVA decida el tamaño del cuerpo y el Sistema de cálculo de IVA puede formar una respuesta, THEN THE Sistema de cálculo de IVA SHALL responder `500` con el Problema sanitizado `INTERNAL_SERVER_ERROR`. (4. Criterio de aceptación.)
- **`REQ-03.5`**: IF ocurre una falla no controlada después de que el Sistema de cálculo de IVA decide responder `413` y antes de enviar esa respuesta, THEN THE Sistema de cálculo de IVA SHALL responder igualmente `413` con el Problema sanitizado `REQUEST_BODY_TOO_LARGE`. (5. Criterio de aceptación.)

## Checklist Transversal Resuelto

| Pregunta | Cierre |
| --- | --- |
| ¿Cómo se miden textos, blancos y recortes? | **Definición:** `neto` y `tasa` son strings ASCII exactos. No se recortan ni normalizan; un blanco dentro de esos valores los vuelve inválidos. El blanco JSON entre tokens está permitido. |
| ¿Cuál es la forma canónica de identificadores y rutas? | **Definición:** solo existen las Rutas exactas `/` y `/api/calculos-iva`; cualquier variante del path responde `404` después del límite global de cuerpo. |
| ¿En qué formato y zona se devuelven instantes? | **Exclusión:** la Feature no usa ni devuelve instantes. |
| ¿Qué estados existen? | **Exclusión:** el cálculo no persiste estado ni tiene máquina de estados. |
| ¿Qué rutas son públicas y qué ocurre con Authorization? | **Definición:** `GET /` y `POST /api/calculos-iva` son públicas. La Feature no procesa `Authorization`; su ausencia, otro esquema o repeticiones no alteran las respuestas definidas. |
| ¿Cómo se determina el dueño y la respuesta ante recurso ajeno? | **Exclusión:** no hay recursos persistidos ni propietarios. |
| ¿Qué precedencia tienen tamaño, ruta, método y validación? | **Definición:** para toda solicitud que alcanza la aplicación, si ocurre una falla no controlada antes de decidir el tamaño del cuerpo y el Sistema puede formar una respuesta, devuelve `500`. En ausencia de esa falla, `413` por cuerpo de más de 1024 bytes precede a todo y no se reemplaza. Tras decidir que el cuerpo no supera 1024 bytes, una falla no controlada antes del Inicio del envío de una respuesta devuelve `500` y prevalece sobre el resultado aún no enviado; una falla posterior cierra la conexión sin completar el cuerpo. Si no ocurre una falla no controlada, siguen `404`, `405` y, solo para el `POST` exacto de la API, `422`. |
| ¿Qué tipo, rango, formato y miembros admite cada campo? | **Definición:** la Solicitud de cálculo válida fija tipos string, rango, formato, alfabeto ASCII, miembros exactos y prohíbe miembros extra y repetidos. |
| ¿Qué pasa con query desconocida, repetida o vacía? | **Definición:** la API de cálculo no admite query; cualquier query vuelve inválida la solicitud. |
| ¿Cuál es el límite de cuerpo y cuándo se evalúa? | **Definición:** es 1 KiB y se evalúa antes de ruta, método y contenido en todas las rutas. |
| ¿Hay formato de error único? | **Definición:** todos los errores `404`, `405`, `413`, `422` y `500` generados por la aplicación usan el Problema sanitizado con media type, conjunto de miembros y valores constantes definidos. Las respuestas de protocolo que el servidor HTTP genera antes de invocar la aplicación están fuera de alcance. |
| ¿Algún error refleja entradas? | **Definición:** ningún Problema sanitizado refleja datos de path, método, query, encabezados, cuerpo, valores, nombres de miembros ni detalles internos. |
| ¿Cómo se trata la correlación? | **Definición:** el servidor genera un UUID opaco nuevo por cada respuesta generada por la aplicación; esas respuestas llevan `X-Correlation-ID` y los Problemas sanitizados generados por la aplicación lo incluyen también en el cuerpo. Las respuestas de protocolo previas a la aplicación están fuera de alcance. |
| ¿Se exponen `/docs` o `/openapi.json`? | **Definición:** son paths inexistentes y responden `404` tras la evaluación del límite global de cuerpo. |
| ¿Se admite CORS? | **Definición:** no; `OPTIONS` recibe `405` tras el límite global y no se emiten encabezados CORS. |
| ¿Qué datos se registran en logs? | **Definición:** la Feature no registra cuerpos de solicitud, encabezados, tokens ni datos personales. |
| ¿Qué revelan los encabezados de respuesta? | **Definición:** la Feature no expone versiones de dependencias ni del servidor en encabezados de respuesta. |
| ¿Existen listados o paginación? | **Exclusión:** la Feature no expone colecciones ni listados. |
| ¿Cada cláusula tiene estrategia de prueba? | **Definición:** `REQ-01.1` y `REQ-01.2` tendrán pruebas de propiedad; `REQ-01.3` a `REQ-01.9`, `REQ-02.1` y `REQ-03.1` a `REQ-03.5` tendrán pruebas de integración; `REQ-02.2` a `REQ-02.9` tendrán inspecciones estáticas automatizadas y trazables del HTML y JavaScript entregado. La conducta mostrada en navegador se verificará manualmente durante la demo, sin nuevas dependencias. |
| ¿Las propiedades usan un oráculo independiente? | **Definición:** las propiedades de cálculo usarán un modelo entero de centavos independiente de la implementación, con los perfiles `ci` de 200 ejemplos y `gate` de 500. |
| ¿Qué debe ocurrir antes de la firma? | **Definición:** antes de Gate 1 se ejecutará el lint de spec, se registrará el análisis con el hash vigente y se resolverán todos los hallazgos. |

## Clarifications

| ID | Decisión | Criterio afectado |
| --- | --- | --- |
| CLR-01 | La API se fija en `POST /api/calculos-iva`; `neto` acepta exactamente la expresión regular declarada, incluido cero, uno o dos decimales. Para cada Solicitud de cálculo válida, el Resultado de cálculo devuelve `neto` igual al Neto recibido formateado con dos decimales y `tasa` idéntica al string recibido. | REQ-01.1 a REQ-01.5 |
| CLR-02 | Cada activación del control de consulta envía exactamente una solicitud `POST` a `/api/calculos-iva`, sin query y con exactamente un encabezado `Content-Type: application/json`; el cuerpo es un objeto JSON con `neto` idéntico a `input.value` y `tasa` idéntica a `select.value`, sin recortes ni conversión de coma decimal, incluso cuando esos valores sean inválidos. Con un `200`, escribe los strings recibidos en `#iva` y `#total` mediante `textContent` y vacía `#error-calculo.textContent`; con otro estado o una Falla de red, vacía ambos elementos y escribe exactamente `No se pudo calcular el IVA.` en `#error-calculo` mediante `textContent`. | REQ-02.2 a REQ-02.9 |
| CLR-03 | Si ocurre una falla no controlada antes de decidir el tamaño del cuerpo y el Sistema puede formar una respuesta, responde `500`. En ausencia de esa falla, el límite de 1 KiB precede a cualquier enrutamiento o validación en todas las solicitudes, incluso las dirigidas a rutas inexistentes o con método no permitido. El `413` ya decidido no se reemplaza; una falla no controlada posterior a la decisión de cuerpo dentro del límite y anterior al Inicio del envío de una respuesta reemplaza cualquier resultado pendiente por `500`. Una falla posterior al inicio no se reemplaza por `500` y cierra la conexión sin completar el cuerpo. | REQ-01.1 a REQ-01.8, REQ-02.1, REQ-03.1, REQ-03.2, REQ-03.4, REQ-03.5 |
| CLR-04 | CORS está desactivado; la API se consume desde la Página servida por el mismo origen. | REQ-01.9 |

## Client Approval Checklist

- [ ] `REQ-01.1` a `REQ-01.9` — API, resultado vinculado a la entrada, precedencia, CORS y validación aprobadas.
- [ ] `REQ-02.1` a `REQ-02.9` — Página pública, transmisión literal para cualquier valor, resultado y errores aprobados.
- [ ] `REQ-03.1` a `REQ-03.5` — Rutas, precedencia de fallas, errores y correlación aprobados.
- [ ] Checklist transversal — cierres revisados.
