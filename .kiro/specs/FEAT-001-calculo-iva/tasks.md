# Implementation Plan: FEAT-001 — Cálculo de IVA

## Overview

Plan TDD para entregar el cálculo público de IVA por API y Página de cálculo, sin persistencia, autenticación ni CORS. Cada paso conserva la precedencia global de cuerpo, falla no controlada, ruta, método y validación definida en requisitos v1.2.0.

> Las tareas siguen RED → GREEN → REFACTOR. Este documento es un plan y no autoriza su ejecución.

## Tasks

- [ ] 1.1 Crear los contratos inmutables de dominio y aplicación para `TasaPermitida`, `ResultadoCalculo`, `ResultadoCalculoDTO`, el calculador y el servicio, sin lógica de negocio.
  - Crear la estructura de paquetes de `modules/calculo_iva` y los DTOs tipados sin tablas ni dependencias de infraestructura.
  - _Requirements: REQ-01.1, REQ-01.2, REQ-01.3_

- [ ] 1.2 Crear los contratos de transporte y composición sin implementar resultados de negocio.
  - Declarar el esquema estricto, el lector JSON con detección de duplicados, las interfaces de límite global, correlación, Problema sanitizado, router, Página y el proveedor de servicio en `wiring.py`.
  - _Requirements: REQ-01.4 a REQ-01.7, REQ-02.1, REQ-02.2, REQ-03.1 a REQ-03.3_

- [ ]* 2.1 Escribir la prueba RED de `PROP-01` en `tests/properties/test_calculo_iva_pbt.py`.
  - **Property 1: Resultado equivalente al modelo entero de centavos**.
  - Usar Hypothesis con un oráculo entero independiente, el rango inclusivo completo, ejemplos de límite y familias de empates para las tres tasas.
  - Marcar con `@pytest.mark.req("FEAT-001:REQ-01.1")`, `@pytest.mark.req("FEAT-001:REQ-01.2")` y `@pytest.mark.prop("FEAT-001:PROP-01")`.
  - _Requirements: REQ-01.1, REQ-01.2_

- [ ]* 2.2 Escribir pruebas unitarias RED del cálculo y el DTO.
  - Cubrir los límites, las tres tasas, entradas con cero, uno y dos decimales, redondeos mitad hacia arriba, suma del Total y formato de salida de dos decimales.
  - _Requirements: REQ-01.1, REQ-01.2, REQ-01.3_

- [ ]* 2.3 Escribir pruebas de integración RED del contrato de API, precedencia y errores.
  - Cubrir `200`, categorías de `422`, cuerpo de 1025 bytes que gana sobre ruta, método y contenido, y que un `413` ya decidido no se reemplaza por una falla posterior; cubrir también una falla no controlada posterior a la decisión de cuerpo dentro del límite que prevalece sobre un resultado pendiente con `500`.
  - Cubrir rutas no exactas sin redirect, `405` incluido `OPTIONS`, CORS desactivado, Problemas sanitizados, correlación y `500` forzado.
  - Usar marcadores de solicitud para demostrar ausencia de reflexión en cuerpo y encabezados de los errores.
  - _Requirements: REQ-01.3 a REQ-01.7, REQ-03.1 a REQ-03.3_

- [ ]* 2.4 Escribir pruebas de integración RED de la Página de cálculo.
  - Comprobar `200`, `Content-Type: text/html; charset=utf-8`, controles requeridos, tres tasas, ausencia de recursos externos y transmisión literal sin normalización solo para la Solicitud de cálculo válida completa.
  - Comprobar que el script asigna el `200` con `textContent` a `#iva` y `#total`, y que ante un estado distinto de `200` o una Falla de red vacía ambos elementos y asigna exactamente `No se pudo calcular el IVA.` a `#error-calculo.textContent`.
  - _Requirements: REQ-02.1 a REQ-02.5_

- [ ] 3. Checkpoint - Ensure all tests pass, ask the user if questions arise.
  - Confirmar que los contratos y la evidencia RED fallan solo por comportamiento aún no implementado.

- [ ] 4.1 Implementar el calculador puro y el DTO canónico hasta satisfacer la evidencia de dominio.
  - Usar `Decimal` y `ROUND_HALF_UP`; calcular el Total como Neto más IVA; formatear valores a dos decimales y preservar la representación de Tasa.
  - Corregir solo producción si `PROP-01` encuentra un contraejemplo y fijarlo como `@example`.
  - _Requirements: REQ-01.1, REQ-01.2, REQ-01.3_

- [ ] 4.2 Implementar el esquema, el parser y el router de cálculo válido e inválido.
  - Aceptar exclusivamente el contrato de Solicitud de cálculo válida, incluidos cero, uno o dos decimales según la regex; permitir blanco JSON entre tokens y no normalizar valores.
  - Traducir cualquier Solicitud de cálculo inválida a `422 INVALID_CALCULATION_REQUEST`.
  - _Requirements: REQ-01.3, REQ-01.5_

- [ ] 4.3 Implementar límite global, correlación, Problemas sanitizados y clasificación previa de ruta y método.
  - Aplicar `413` antes de ruta, método y parser en todas las solicitudes y no reemplazar un `413` ya decidido. Tras decidir un cuerpo dentro del límite, traducir una falla no controlada previa al envío a `500`, que prevalece sobre el resultado pendiente; producir `404`, `405` y encabezados de correlación conforme al contrato cerrado; eliminar encabezados CORS y de versión.
  - _Requirements: REQ-01.4, REQ-01.6, REQ-01.7, REQ-03.1, REQ-03.2, REQ-03.3_

- [ ] 4.4 Implementar la Página de cálculo autónoma.
  - Servir HTML UTF-8 sin recursos externos. Para textos que formen una Solicitud de cálculo válida completa, enviar los valores de los controles sin recortes ni conversión; para un `200`, escribir IVA y Total con `textContent`; ante otro estado o una Falla de red, vaciar resultados y escribir exactamente `No se pudo calcular el IVA.` mediante `#error-calculo.textContent`.
  - _Requirements: REQ-02.1 a REQ-02.5_

- [ ] 5.1 Integrar la fábrica de aplicación y el wiring de la Feature.
  - Registrar los componentes en el orden de precedencia requerido, desactivar documentación interactiva y OpenAPI, y conectar el router con el servicio mediante `wiring.py`.
  - _Requirements: REQ-01.3 a REQ-01.7, REQ-02.1, REQ-03.1 a REQ-03.3_

- [ ] 6. Checkpoint - Ensure all tests pass, ask the user if questions arise.
  - Confirmar que la implementación GREEN satisface la evidencia RED sin debilitar aserciones ni modificar el contrato.

- [ ]* 7.1 Ejecutar y mantener la evidencia automatizada de la Feature.
  - Ejecutar ruff, mypy, pruebas unitarias, integración y PBT con perfiles `ci` y `gate`; corregir solo código de producción ante fallos.
  - _Requirements: REQ-01.1 a REQ-01.7, REQ-02.1 a REQ-02.5, REQ-03.1 a REQ-03.3_

## Notes

- Las tareas marcadas con `*` son evidencia de pruebas opcional en la interfaz de tareas; deben conservarse para mantener la trazabilidad TDD de la Feature.
- No hay tareas manuales de navegador: la Página se verifica con pruebas automatizadas de su HTML y JavaScript entregado.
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
