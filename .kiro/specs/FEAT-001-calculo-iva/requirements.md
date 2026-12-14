# Requirements Document

> **Feature**: `FEAT-001` — Cálculo de IVA  
> **Versión**: `1.0.0`  
> **Talla**: `XS` (1 SP)  
> **Estado Gate 1 (Analyze Requirements)**: `PENDIENTE`

## Introduction

El Sistema de cálculo de IVA permite a un Visitante obtener el IVA y el Total de un Importe neto sin hacer cálculos manuales. La Feature ofrece el mismo cálculo público desde una página web y una API, sin persistir datos, usuarios ni historial.

- **Objetivo de negocio**: mostrar un Total que siempre sea igual al Neto más el IVA, al centavo.
- **Actor**: Visitante anónimo.
- **Dependencias**: ninguna.
- **Fuera de alcance**: autenticación, autorización, JWT, roles, idempotencia, trazabilidad por actor, persistencia, historial, usuarios, cookies, monedas, tasas configurables, límites de concurrencia, peticiones salientes, documentación interactiva y rutas de salud.

## Glossary

- **Sistema de cálculo de IVA**: la aplicación pública que expone la Página de cálculo y la API de cálculo.
- **Visitante**: persona anónima que usa el Sistema de cálculo de IVA.
- **Página de cálculo**: recurso público `GET /`, servido por el Sistema de cálculo de IVA, con controles para introducir un Neto, seleccionar una Tasa y consultar el cálculo.
- **API de cálculo**: recurso público `POST /api/calculos-iva`; no admite parámetros de query.
- **Solicitud válida**: solicitud a la API de cálculo cuyo cuerpo no supera 1 KiB, usa el media type `application/json` y contiene un objeto JSON con los miembros `neto` y `tasa`, cada uno exactamente una vez y sin miembros adicionales. El valor de `neto` es un string ASCII que coincide por completo con `(?:0|[1-9][0-9]{0,6})(?:\.[0-9]{1,2})?`, representa un Decimal mayor que cero y menor o igual que `1000000.00`. El valor de `tasa` es exactamente uno de los strings `21`, `10.5` o `27`.
- **Solicitud inválida**: una solicitud dirigida a la API de cálculo que no es una Solicitud válida, incluidos un cuerpo ausente, demasiado grande, que no es un objeto JSON, JSON malformado, un miembro faltante, adicional o repetido, tipo no string, caracteres fuera de ASCII, espacios, un formato decimal no canónico, un valor fuera de rango, una Tasa no permitida, un media type distinto de `application/json`, un encabezado `Content-Type` repetido, o cualquier parámetro de query, vacío o repetido.
- **Neto**: el Decimal de `neto`, expresado con dos decimales en una respuesta correcta.
- **Tasa**: la alícuota de IVA seleccionada, expresada en porcentaje y limitada a `21`, `10.5` o `27`.
- **IVA**: `Neto × Tasa / 100`, redondeado a dos decimales con la regla mitad hacia arriba.
- **Total**: `Neto + IVA`, expresado con dos decimales.
- **Resultado de cálculo**: objeto JSON con los strings `neto`, `tasa`, `iva` y `total`; `neto`, `iva` y `total` se expresan siempre con dos decimales y `tasa` conserva una de las tres representaciones permitidas.
- **Problema sanitizado**: respuesta RFC 7807 con `type`, `title`, `status`, `code` y `correlation_id`, sin copiar valores recibidos, nombres de miembros recibidos, encabezados recibidos ni detalles internos. El Sistema genera un `correlation_id` opaco nuevo para cada respuesta y lo devuelve también en `X-Correlation-ID`; ignora cualquier `X-Correlation-ID` entrante.
- **Precedencia de la API de cálculo**: para `POST /api/calculos-iva`, el límite de 1 KiB se evalúa antes del análisis y la validación de la Solicitud válida; una superación devuelve `413` con un Problema sanitizado. Tras ese límite, toda Solicitud inválida devuelve `422` con un Problema sanitizado. Las rutas inexistentes devuelven `404` y los métodos no permitidos en una ruta existente devuelven `405`, ambos con un Problema sanitizado y sin requerir autenticación.

## Requirements

### Requirement 1: Cálculo de IVA por API

**User Story:** Como Visitante, quiero solicitar por API el IVA y el Total de un Neto con una Tasa permitida, para usar el resultado exacto al centavo en otra interfaz.

#### Acceptance Criteria

- **`REQ-01.1`**: THE Sistema de cálculo de IVA SHALL producir cada Resultado de cálculo según las definiciones de Neto, Tasa, IVA y Total. (1. Criterio de aceptación.)
- **`REQ-01.2`**: WHEN la API de cálculo recibe una Solicitud válida, THE Sistema de cálculo de IVA SHALL responder `200` con el Resultado de cálculo. (2. Criterio de aceptación.)
- **`REQ-01.3`**: IF la API de cálculo recibe una Solicitud inválida, THEN THE Sistema de cálculo de IVA SHALL responder conforme a la Precedencia de la API de cálculo con un Problema sanitizado. (3. Criterio de aceptación.)

### Requirement 2: Página pública de cálculo

**User Story:** Como Visitante, quiero calcular IVA desde una página web, para ver el IVA y el Total sin calcularlos manualmente.

#### Acceptance Criteria

- **`REQ-02.1`**: WHEN un Visitante solicita `GET /`, THE Sistema de cálculo de IVA SHALL responder `200` con la Página de cálculo. (1. Criterio de aceptación.)
- **`REQ-02.2`**: WHEN un Visitante solicita un cálculo válido mediante la Página de cálculo, THE Sistema de cálculo de IVA SHALL mostrar el IVA y el Total del Resultado de cálculo mediante `textContent`. (2. Criterio de aceptación.)

## Checklist Transversal Resuelto

| Pregunta | Cierre |
| --- | --- |
| ¿Cómo se miden textos, blancos y recortes? | **Definición:** `neto` y `tasa` son strings ASCII exactos de la Solicitud válida. No se recortan; cualquier blanco, Unicode o carácter de ancho cero los vuelve inválidos. |
| ¿Cuál es la forma canónica de identificadores? | **Exclusión:** la Feature no usa identificadores de recursos. |
| ¿En qué formato y zona se devuelven instantes? | **Exclusión:** la Feature no usa ni devuelve instantes. |
| ¿Qué estados existen? | **Exclusión:** el cálculo no persiste estado ni tiene máquina de estados. |
| ¿Qué rutas son públicas y qué ocurre con Authorization? | **Definición:** `GET /` y `POST /api/calculos-iva` son públicas. La Feature no procesa `Authorization`; su ausencia, otro esquema o repeticiones no alteran las respuestas definidas. |
| ¿Qué claims, algoritmos y causas de 401 se aceptan? | **Exclusión:** autenticación JWT y respuestas `401` no aplican en esta demo. |
| ¿Cómo se determina el dueño y la respuesta ante recurso ajeno? | **Exclusión:** no hay recursos persistidos ni propietarios. |
| ¿Qué precedencia tienen tamaño, ruta, método y validación? | **Definición:** la Precedencia de la API de cálculo define `413` antes de `422`; rutas inexistentes devuelven `404` y métodos no permitidos `405`. No hay autenticación, roles, recursos, estados ni versiones que ordenar. |
| ¿Las rutas públicas siguen la misma precedencia? | **Definición:** no existe `GET /health`; la Página de cálculo no recibe cuerpo. La API de cálculo usa la Precedencia de la API de cálculo sin autenticar. |
| ¿Qué tipo, rango, formato y miembros admite cada campo? | **Definición:** la Solicitud válida fija tipo string, rango, formato, alfabeto ASCII, miembros exactos y prohíbe miembros extra. |
| ¿Qué pasa con query desconocida, repetida o vacía? | **Definición:** la API de cálculo no admite query; cualquier query vuelve inválida la solicitud. |
| ¿Cuál es el límite de cuerpo y cuándo se evalúa? | **Definición:** el límite es 1 KiB y se evalúa antes de analizar el cuerpo. |
| ¿Hay formato de error único? | **Definición:** los errores de esta Feature usan un Problema sanitizado, incluidos `404`, `405`, `413` y `422`. |
| ¿Algún error refleja entradas? | **Definición:** ningún Problema sanitizado refleja valores, nombres de miembros, encabezados ni detalles internos recibidos. |
| ¿Cómo se trata la correlación? | **Definición:** el servidor genera un `correlation_id` nuevo por respuesta, lo devuelve en cuerpo y encabezado, e ignora uno entrante. |
| ¿Cómo opera idempotencia? | **Exclusión:** la API es una consulta sin efectos ni persistencia; idempotencia no aplica. |
| ¿Qué garantiza la concurrencia y las transacciones? | **Exclusión:** no hay escrituras, tablas, transacciones ni control de versión. |
| ¿Qué variables y secretos requiere la Feature? | **Exclusión:** la Feature no incorpora variables de entorno, secretos ni URLs configurables; la configuración de plataforma queda fuera de alcance. |
| ¿Se exponen `/docs` o `/openapi.json`? | **Exclusión:** la documentación interactiva y OpenAPI están fuera de alcance; esas rutas deben responder `404` con un Problema sanitizado. |
| ¿Qué datos se registran en logs? | **Definición:** la Feature no registra cuerpos de solicitud, encabezados, tokens ni datos personales. |
| ¿Qué revelan los encabezados de respuesta? | **Definición:** la Feature no expone versiones de dependencias ni del servidor en encabezados de respuesta. |
| ¿Existen listados o paginación? | **Exclusión:** la Feature no expone colecciones ni listados. |
| ¿Las cláusulas son atómicas? | **Definición:** cada criterio `REQ-01.1` a `REQ-02.2` tiene una condición o alcance y un resultado verificable. |
| ¿Cada cláusula tiene estrategia de prueba? | **Definición:** `REQ-01.1` y `REQ-01.2` tendrán pruebas unitarias, de propiedad e integración; `REQ-01.3` pruebas de integración de entradas inválidas; `REQ-02.1` prueba de integración; `REQ-02.2` verificación manual en la demo. |
| ¿Las propiedades usan un oráculo independiente? | **Definición:** la propiedad de cálculo usará un modelo Decimal de referencia independiente de la implementación, con al menos 100 ejemplos. |
| ¿Qué debe ocurrir antes de la firma? | **Definición:** antes de Gate 1 se ejecutará el lint de spec, se registrará el análisis con el hash vigente y se resolverán todos los hallazgos. |

## Clarifications

| ID | Decisión | Criterio afectado |
| --- | --- | --- |
| CLR-01 | La API se fija en `POST /api/calculos-iva` y devuelve strings decimales canónicos para impedir pérdidas por `float`. | REQ-01.1, REQ-01.2 |
| CLR-02 | La presentación visual de la Página de cálculo se verifica manualmente durante la demo. | REQ-02.2 |

## Client Approval Checklist

- [ ] `REQ-01.1` a `REQ-01.3` — API y validación aprobadas.
- [ ] `REQ-02.1` a `REQ-02.2` — Página pública y verificación manual aprobadas.
- [ ] Checklist transversal — cierres revisados.
