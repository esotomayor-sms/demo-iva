# Implementation Plan: FEAT-001 — Cálculo de IVA

## Overview

Plan TDD para entregar el cálculo público de IVA por API y Página de cálculo, sin persistencia, autenticación ni CORS. Cada paso conserva la precedencia global de cuerpo, falla no controlada, ruta, método y validación definida en requisitos v1.4.3.

> Las tareas siguen RED → GREEN → REFACTOR. Este documento es un plan y no autoriza su ejecución.

## Tasks

- [ ] 1.1 Crear los contratos inmutables de dominio y aplicación para `TasaPermitida`, `ResultadoCalculo`, `ResultadoCalculoDTO`, el calculador y el servicio, sin lógica de negocio.
  - Crear la estructura de paquetes de `modules/calculo_iva` y los DTOs tipados sin tablas ni dependencias de infraestructura; fijar `neto` formateado desde la entrada y `tasa` preservada literalmente en el contrato de salida.
  - _Requirements: REQ-01.1 a REQ-01.5_

- [ ] 1.2 Crear los contratos de transporte y composición sin implementar resultados de negocio.
  - Declarar el esquema estricto, el lector JSON con detección de duplicados, las interfaces de límite global, correlación, Problema sanitizado, router, Página y el proveedor de servicio en `wiring.py`, incluido el contrato de solicitud `POST` exacta de la Página con `Content-Type: application/json` y la comparación byte a byte del valor completo de `Content-Type` de la API.
  - _Requirements: REQ-01.6 a REQ-01.9, REQ-02.1 a REQ-02.4, REQ-03.1 a REQ-03.5_

- [ ]* 2.1 Escribir la prueba RED de `PROP-01` en `tests/properties/test_calculo_iva_pbt.py`.
  - **Property 1: Resultado equivalente al modelo entero de centavos**.
  - Usar Hypothesis con un oráculo entero independiente, el rango inclusivo completo, ejemplos de límite y familias de empates para las tres tasas.
  - Marcar con `@pytest.mark.req("FEAT-001:REQ-01.1")`, `@pytest.mark.req("FEAT-001:REQ-01.2")` y `@pytest.mark.prop("FEAT-001:PROP-01")`.
  - _Requirements: REQ-01.1, REQ-01.2_

- [ ]* 2.2 Escribir pruebas unitarias RED del cálculo y el DTO.
  - Cubrir los límites, las tres tasas, entradas con cero, uno y dos decimales, redondeos mitad hacia arriba, suma del Total, formato de salida de dos decimales y la conservación de `tasa` recibida.
  - _Requirements: REQ-01.1 a REQ-01.5_

- [ ]* 2.3 Escribir pruebas de integración RED del contrato de API, precedencia y errores.
  - Cubrir `200`, incluidos `neto` formateado desde la entrada y `tasa` idéntica al string recibido; y categorías de `422`, incluidos `Content-Type` con parámetros, espacios o diferencias de mayúsculas, decodificación UTF-8 inválida, JSON malformado, anidamiento JSON excesivo y conversión o validación de `Decimal`, que son condiciones controladas. Cubrir cuerpo de 1025 bytes que gana sobre ruta, método y contenido, y que un `413` ya decidido no se reemplaza por una falla posterior.
  - Cubrir una falla no controlada antes de decidir el tamaño del cuerpo, cuando se puede formar una respuesta, y una falla posterior a la decisión de cuerpo dentro del límite pero anterior al envío de la línea de estado y encabezados; ambas deben prevalecer con `500` sobre el resultado pendiente. Verificar que una falla después de iniciar la respuesta no intenta reemplazarla con `500` y cierra la conexión sin completar el cuerpo. En consecuencia, verificar que los caminos `200`, `404`, `405` y `422` solo aplican cuando no ocurre ninguna de esas dos fallas, según `REQ-01.1` a `REQ-01.5`, `REQ-01.7`, `REQ-01.8`, `REQ-02.1` y `REQ-03.1`.
  - Cubrir rutas no exactas sin redirect, `405` incluido `OPTIONS`, CORS desactivado, Problemas sanitizados y correlación exclusivamente para respuestas generadas por la aplicación y `500` forzado. Excluir del alcance de la Feature las respuestas de protocolo que el servidor HTTP genera antes de invocar la aplicación. Usar marcadores de solicitud para demostrar ausencia de reflexión en cuerpo y encabezados de los errores.
  - _Requirements: REQ-01.3 a REQ-01.9, REQ-02.1, REQ-03.1 a REQ-03.5_

- [ ]* 2.4 Escribir la prueba RED del recurso de página y las inspecciones estáticas trazables de su HTML y JavaScript.
  - Obtener `GET /` para comprobar `200` y `Content-Type: text/html; charset=utf-8`; inspeccionar el HTML y JavaScript entregado para comprobar controles requeridos, tres tasas, ausencia de recursos externos y que cada activación emite exactamente un `POST` a `/api/calculos-iva`, sin query y con exactamente un `Content-Type: application/json`, con un objeto JSON cuyo `neto` es igual a `input.value` y cuya `tasa` es igual a `select.value`, incluso para valores inválidos.
  - Inspeccionar las asignaciones con `textContent` para `200`, incluido el vaciado de `#error-calculo`, estado distinto de `200` y Falla de red. Esta tarea no ejecuta JavaScript ni agrega dependencias; la conducta en navegador queda para comprobación manual durante la demo.
  - _Requirements: REQ-02.1 a REQ-02.9_

- [ ] 3. Checkpoint - Ensure all tests pass, ask the user if questions arise.
  - Confirmar que los contratos y la evidencia RED fallan solo por comportamiento aún no implementado.

- [ ] 4.1 Implementar el calculador puro y el DTO canónico hasta satisfacer la evidencia de dominio.
  - Usar `Decimal` y `ROUND_HALF_UP`; calcular el Total como Neto más IVA; formatear `neto`, IVA y Total a dos decimales y preservar la representación de Tasa recibida.
  - Corregir solo producción si `PROP-01` encuentra un contraejemplo y fijarlo como `@example`.
  - _Requirements: REQ-01.1 a REQ-01.5_

- [ ] 4.2 Implementar el esquema, el parser y el router de cálculo válido e inválido.
  - Aceptar exclusivamente el contrato de Solicitud de cálculo válida, incluidos cero, uno o dos decimales según la regex; permitir blanco JSON entre tokens y no normalizar valores. Aceptar `Content-Type` solo cuando su valor completo coincide byte a byte con `application/json`, sin parámetros, espacios ni diferencias de mayúsculas. Clasificar como condiciones controladas de Solicitud de cálculo inválida los errores de decodificación UTF-8, JSON malformado, anidamiento JSON excesivo y conversión o validación de `Decimal`.
  - Traducir cualquier Solicitud de cálculo inválida a `422 INVALID_CALCULATION_REQUEST` y entregar el Resultado de cálculo enlazado al Neto y la Tasa recibidos.
  - _Requirements: REQ-01.3 a REQ-01.5, REQ-01.7_

- [ ] 4.3 Implementar límite global, correlación, Problemas sanitizados y clasificación previa de ruta y método.
  - Si una falla no controlada, entendida como una excepción restante no mapeada a `404`, `405`, `413` o `422`, ocurre antes de decidir el tamaño del cuerpo y se puede formar una respuesta, traducirla a `500`; en ausencia de esa falla, aplicar `413` antes de ruta, método y parser en todas las solicitudes y conservar el `413` ya decidido ante una falla no controlada posterior.
  - Tras decidir un cuerpo dentro del límite, traducir una falla no controlada previa al envío de la línea de estado y los encabezados a `500`, que prevalece sobre el resultado pendiente; si la falla ocurre después de iniciar la respuesta, no intentar sustituirla por un `500` y cerrar la conexión sin completar el cuerpo. Producir `404`, `405`, Problemas sanitizados y encabezados de correlación solo para respuestas generadas por la aplicación, conforme al contrato cerrado; excluir las respuestas de protocolo que el servidor HTTP genera antes de invocar la aplicación y eliminar encabezados CORS y de versión.
  - Mantener las guardas de las salidas pendientes `200`, `404`, `405` y `422`: solo aplican si no ocurre una falla no controlada antes de decidir el tamaño del cuerpo ni después de decidir un cuerpo dentro del límite y antes de enviar la línea de estado y los encabezados; de ese modo se preserva la precedencia de `REQ-03.4` y `REQ-03.2`.
  - _Requirements: REQ-01.1 a REQ-01.8, REQ-02.1, REQ-03.1 a REQ-03.5_

- [ ] 4.4 Implementar la Página de cálculo autónoma.
  - Servir HTML UTF-8 sin recursos externos. En cada activación del control de consulta, enviar exactamente un `POST` a `/api/calculos-iva`, sin query y con exactamente un `Content-Type: application/json`, con `input.value` y `select.value` literalmente en un objeto JSON, sin recortes ni conversión, incluso cuando sean inválidos; para un `200`, escribir IVA y Total con `textContent` y vaciar `#error-calculo.textContent`; ante otro estado o una Falla de red, vaciar resultados y escribir exactamente `No se pudo calcular el IVA.` mediante `#error-calculo.textContent`.
  - _Requirements: REQ-02.1 a REQ-02.9_

- [ ] 5.1 Integrar la fábrica de aplicación y el wiring de la Feature.
  - Registrar los componentes en el orden de precedencia requerido, desactivar documentación interactiva y OpenAPI, y conectar el router con el servicio mediante `wiring.py`.
  - _Requirements: REQ-01.3 a REQ-01.9, REQ-02.1, REQ-03.1 a REQ-03.5_

- [ ] 6. Checkpoint - Ensure all tests pass, ask the user if questions arise.
  - Confirmar que la implementación GREEN satisface la evidencia RED sin debilitar aserciones ni modificar el contrato.

- [ ]* 7.1 Ejecutar y mantener la evidencia automatizada de la Feature.
  - Ejecutar ruff, mypy, pruebas unitarias, integración y PBT con perfiles `ci` y `gate`; corregir solo código de producción ante fallos.
  - _Requirements: REQ-01.1 a REQ-01.9, REQ-02.1 a REQ-02.9, REQ-03.1 a REQ-03.5_

## Notes

- Las tareas marcadas con `*` son evidencia de pruebas opcional en la interfaz de tareas; deben conservarse para mantener la trazabilidad TDD de la Feature.
- La Página se verifica con inspecciones estáticas trazables de su HTML y JavaScript entregado. La conducta en navegador se comprueba manualmente durante la demo y no requiere una dependencia adicional.
- Cada test debe incluir los marcadores `req` y, para `PROP-01`, el marcador `prop` definidos por el proyecto.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4"] },
    { "id": 2, "tasks": ["3"] },
    { "id": 3, "tasks": ["4.1", "4.2", "4.3", "4.4"] },
    { "id": 4, "tasks": ["5.1"] },
    { "id": 5, "tasks": ["6"] },
    { "id": 6, "tasks": ["7.1"] }
  ]
}
```
