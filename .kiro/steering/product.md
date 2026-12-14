---
inclusion: always
---
# Product Context & Domain Overview (`product.md`)

## 1. Propósito del Producto y Visión de Negocio
- **Nombre del Producto**: `demo-iva`
- **Cliente / Unidad de Negocio**: `Demo SF-GF`
- **Problema Central que Resuelve**: una persona necesita saber el IVA y el total de un importe neto sin calcularlos a mano. Es un producto de demostración del framework.
- **Métrica Primaria de Éxito (North Star KPI)**: el total mostrado es siempre igual a neto más IVA, al centavo.

## 2. Actores y Roles del Sistema
| Actor / Rol | Descripción | Nivel de Confianza / Autenticación |
| :--- | :--- | :--- |
| `Visitante` | Ingresa un importe neto, elige una tasa y ve el resultado | Anónimo (ver «Decisiones de la demo») |

## 3. Glosario de Lenguaje Ubicuo
- **`Neto`**: importe sin IVA.
- **`Tasa`**: alícuota de IVA; solo `21`, `10.5` o `27` (porcentaje).
- **`IVA`**: `Neto × Tasa / 100`, redondeado a 2 decimales (mitad hacia arriba).
- **`Total`**: `Neto + IVA`.

## 4. Invariantes Globales de Negocio
1. Los importes se calculan con `Decimal`, nunca con `float`.
2. `Total` es exactamente `Neto + IVA`.

## 5. Límites del Sistema (Out of Scope Explícito)
- Sin persistencia, historial, usuarios, monedas ni tasas configurables.

## 6. Decisiones de la demo
Estas decisiones prevalecen sobre `security-policies.md`, `tech.md` y `structure.md`; lo excluido no es un defecto.
- **No aplica**: autenticación JWT, roles, BOLA, idempotencia, trazabilidad por actor, base de datos y límites de tasa. El cálculo es público y no guarda nada.
- **Front-end**: una sola página en `GET /`, HTML con CSS y JavaScript propios sin framework, sin paso de build y sin recursos externos, servida por la misma aplicación FastAPI. El JavaScript escribe los resultados con `textContent`.
- **Se mantienen**: validación estricta de entradas y errores que no reflejan los valores recibidos.

## 7. Referencias Vivas del Proyecto
- Mapa Maestro de Features: #[[file:.kiro/specs/_feature-map.md]]
