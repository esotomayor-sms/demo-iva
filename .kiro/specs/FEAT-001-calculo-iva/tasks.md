# Implementation Plan: FEAT-001 — Cálculo de IVA

## Overview

Plan TDD para entregar el cálculo público de IVA por API y página web, sin persistencia ni autenticación.

> Las tareas siguen el ciclo TDD: contratos mínimos, pruebas RED, implementación GREEN y validación. Este plan no autoriza la ejecución de tareas.

## Tasks

- [ ] 1.1 Crear las estructuras de paquete y los contratos inmutables de dominio y aplicación: `TasaPermitida`, `ResultadoCalculo`, `ResultadoCalculoDTO`, firmas del calculador y del servicio, sin lógica de negocio.  
  _Requirements: REQ-01.1, REQ-01.2_
- [ ] 1.2 Añadir los esqueletos de presentación: esquema Pydantic estricto, lector JSON que detecte claves repetidas, middleware de correlación y límite de cuerpo, fábrica de Problema sanitizado y registro de router sin rutas de documentación.  
  _Requirements: REQ-01.3, REQ-02.1_

### Checkpoint 1: Contratos listos para RED

- [ ] 2.1 [PBT] Escribir en `tests/properties/test_calculo_iva_pbt.py` la prueba RED de `PROP-01`, con enteros de centavos y las tres tasas, oráculo entero independiente, 200 ejemplos en perfil `ci` y marcadores `req` y `prop`.  
  _Requirements: REQ-01.1_
- [ ] 2.2 Escribir pruebas unitarias RED del calculador y servicio para límites, redondeo mitad hacia arriba, total al centavo y serialización de importes con dos decimales.  
  _Requirements: REQ-01.1, REQ-01.2_
- [ ] 2.3 Escribir pruebas de integración RED para `POST /api/calculos-iva`, incluido éxito canónico, límite de 1 KiB antes de parsear, cada categoría de entrada inválida, ausencia de reflexión, `404`, `405`, correlación y rutas de documentación desactivadas.  
  _Requirements: REQ-01.2, REQ-01.3_
- [ ] 2.4 Escribir la prueba de integración RED de `GET /` para validar respuesta `200`, controles de Neto y Tasa y uso de `textContent` en el JavaScript entregado.  
  _Requirements: REQ-02.1, REQ-02.2_

### Checkpoint 2: Evidencia RED completa

- [ ] 3.1 Implementar el calculador puro con `Decimal`, `ROUND_HALF_UP`, tasas cerradas y formateo canónico hasta que pasen las pruebas unitarias y `PROP-01`, sin modificar los tests.  
  _Requirements: REQ-01.1_
- [ ] 3.2 Implementar el servicio, el DTO y el router público para que una Solicitud válida devuelva `200` y el Resultado de cálculo canónico.  
  _Requirements: REQ-01.2_
- [ ] 3.3 Implementar validación de transporte, detección de miembros y encabezados repetidos, límite de cuerpo, handlers sanitizados, correlación y las respuestas `404`, `405`, `413`, `422` y `500`.  
  _Requirements: REQ-01.3_
- [ ] 3.4 Implementar `GET /` con HTML, CSS y JavaScript propios, sin recursos externos, que invoque la API y asigne IVA y Total mediante `textContent`.  
  _Requirements: REQ-02.1, REQ-02.2_

### Checkpoint 3: Implementación GREEN integrada

- [ ] 4.1 Ejecutar el lint, comprobación de tipos, tests unitarios, integración y PBT con los perfiles `ci` y `gate`; corregir código de producción ante cualquier fallo sin debilitar pruebas.  
  _Requirements: REQ-01.1, REQ-01.2, REQ-01.3, REQ-02.1_
- [ ] 4.2 Verificar manualmente en un navegador la Página de cálculo para las tres tasas y registrar el resultado de la demo.  
  _Requirements: REQ-02.2_

## Notes

- No se ejecutará ninguna tarea hasta que una instrucción posterior lo autorice expresamente.
- La evidencia de `REQ-02.2` es una comprobación manual en la demo; el resto de los requisitos tiene evidencia automatizada según el diseño.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4"] },
    { "id": 2, "tasks": ["3.1", "3.2", "3.3", "3.4"] },
    { "id": 3, "tasks": ["4.1", "4.2"] }
  ]
}
```

Dependencies flow from each wave to the next: contracts precede RED tests; RED tests precede their matching production implementation; all GREEN tasks precede automated validation and the manual browser check.
