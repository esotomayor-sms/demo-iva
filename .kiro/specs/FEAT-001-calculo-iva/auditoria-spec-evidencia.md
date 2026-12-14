# Informe de auditoría de especificación — `FEAT-001` Cálculo de IVA

- **Alcance**: `requirements.md` (v1.0.0, Gate 1 `PENDIENTE`), `design.md`, `checklist-transversal.md` y `.kiro/steering/*.md`.
- **Criterio**: `product.md` §6 prevalece sobre `security-policies.md`, `tech.md` y `structure.md`. Lo que esa sección excluye (JWT, roles, BOLA, idempotencia, base de datos, límites de tasa) no se reporta como defecto.
- **Recorrido**: glosario → `REQ-01.1` … `REQ-02.2` → checklist resuelto y clarificaciones → `PROP-01` → preguntas transversales.

## Tabla de precedencia reconstruida

| Operación | Regla | Código | Orden según requisitos | Orden según diseño |
| --- | --- | :---: | --- | --- |
| `POST /api/calculos-iva` | Autenticación / autorización | — | Excluidas | Excluidas |
| `POST /api/calculos-iva` | Cuerpo > 1 KiB | 413 | 1.º (solo para esta ruta) | 1.º (middleware global) |
| `POST /api/calculos-iva` | Query, `Content-Type`, JSON, miembros, tipos, formato, rango | 422 | 2.º («toda Solicitud inválida») | 3.º |
| `POST /api/calculos-iva` | Existencia, estado, conflicto, versión | — | No aplican (sin recursos) | No aplican |
| `GET/PUT/… /api/calculos-iva` | Método no permitido | 405 | **Sin orden frente a 422 ni frente a 413** | 2.º (después de 413) |
| Ruta inexistente (`/docs`, `/openapi.json`, `/health`, …) | Ruta no encontrada | 404 | **Sin orden frente a 413** | 2.º (después de 413) |
| `GET /` | Página | 200 | Sin reglas de rechazo | 413 si el cuerpo supera 1 KiB (middleware global) |
| Cualquiera | Falla no controlada | 500 | **Sin cláusula** | Problema sanitizado |

Cierres transversales que sí están bien resueltos: acceso por objeto (no hay recursos ni propietarios), idempotencia (consulta sin efectos, excluida), concurrencia y fallas de persistencia (no hay escrituras), instantes y «ahora» (no se usan), secretos de la Feature (ninguno) y tratamiento de `Authorization`.

## Hallazgos

1. **severidad**: `CRITICAL`
   - **cláusula o propiedad afectada**: Glosario «Solicitud válida» frente a «Solicitud inválida» (y por lo tanto `REQ-01.2` frente a `REQ-01.3`).
   - **qué dice el texto**: la Solicitud válida acepta todo `neto` que coincida con `(?:0|[1-9][0-9]{0,6})(?:\.[0-9]{1,2})?`, lo que incluye `"100"`, `"100.0"`, `"100.5"` y `"0.10"`. La Solicitud inválida incluye «un formato decimal no canónico», un término que no se define. `"100.0"` no es canónico bajo ninguna lectura natural (ni forma mínima `"100"`, ni dos decimales fijos `"100.00"` como en la salida y en CLR-01). Para esa entrada, `REQ-01.2` exige `200` y `REQ-01.3` exige `422`.
   - **cómo corregirlo**: eliminar «formato decimal no canónico» de la Solicitud inválida y dejar la regex como única definición del formato aceptado. Si se quiere restringir la entrada, definir «canónico» con una regex exacta (por ejemplo, exactamente dos decimales) y alinear la regex de la Solicitud válida con ella. Agregar casos de prueba de frontera (`"100"`, `"100.0"`, `"100.00"`, `"0.10"`).

2. **severidad**: `CRITICAL`
   - **cláusula o propiedad afectada**: `REQ-01.3` y glosario «Precedencia de la API de cálculo».
   - **qué dice el texto**: «Solicitud inválida» es cualquier «solicitud dirigida a la API de cálculo que no es una Solicitud válida», sin restringir el método. La Precedencia dice que «toda Solicitud inválida devuelve `422`» y que «los métodos no permitidos en una ruta existente devuelven `405`», sin orden entre ambas reglas. `GET /api/calculos-iva` cumple las dos condiciones y recibe respuestas distintas. El diseño (paso 3 antes del paso 4) elige `405`, pero el requisito no.
   - **cómo corregirlo**: restringir la Solicitud inválida a `POST /api/calculos-iva` y agregar una cláusula de orden explícita, por ejemplo: «IF la solicitud usa un método distinto de `POST` sobre `/api/calculos-iva`, THEN THE Sistema SHALL responder `405` … antes de evaluar la Solicitud válida». Agregar un test de integración `GET` con query y cuerpo inválido que espere `405`.

3. **severidad**: `HIGH`
   - **cláusula o propiedad afectada**: Glosario «Precedencia de la API de cálculo», `REQ-02.1` y diseño «Request lifecycle and precedence», paso 2.
   - **qué dice el texto**: el requisito limita el control de 1 KiB a `POST /api/calculos-iva`. No dice qué gana si un cuerpo de más de 1 KiB llega a una ruta inexistente (`404`), a un método no permitido (`405`) o a `GET /` (para el cual `REQ-02.1` exige `200`). El diseño pone un middleware global antes del router, que respondería `413` en los tres casos. Así contradice `REQ-02.1` para `GET /` con cuerpo grande y decide sin requisito los casos `404` y `405`.
   - **cómo corregirlo**: declarar en requisitos el alcance del límite. Una opción es «todas las rutas, antes de ruta y método», con `413` ganando sobre `404`, `405`, `422` y `200`. La otra es «solo `POST /api/calculos-iva`», moviendo el middleware detrás del router en el diseño. Cubrir con tests las combinaciones 413+404, 413+405 y `GET /` con cuerpo grande.

4. **severidad**: `HIGH`
   - **cláusula o propiedad afectada**: `REQ-01.3`.
   - **qué dice el texto**: una sola cláusula cubre más de veinte condiciones de rechazo (cuerpo ausente o grande, JSON malformado, no objeto, miembros faltantes, extra o repetidos, tipos, ASCII, espacios, formato, rango, tasa, media type, `Content-Type` repetido, query) y dos resultados (`413` y `422`). Además, el resultado se da por referencia («conforme a la Precedencia») en lugar de ser observable. Ningún test aislado la satisface y queda `PARTIAL` mientras falte una sola categoría. El checklist afirma que «cada criterio … tiene una condición … y un resultado verificable», y para esta cláusula no es cierto.
   - **cómo corregirlo**: partirla en cláusulas atómicas con estado y `code` explícitos. Por ejemplo, `REQ-01.3` «IF el cuerpo supera 1024 bytes THEN `413` `REQUEST_BODY_TOO_LARGE`», `REQ-01.4` «IF la solicitud trae query THEN `422` `INVALID_CALCULATION_REQUEST`», `REQ-01.5` media type, `REQ-01.6` JSON no objeto o malformado, `REQ-01.7` miembros, `REQ-01.8` formato y rango de `neto`, `REQ-01.9` tasa no permitida. Sacar la Precedencia del glosario y expresarla como cláusulas EARS.

5. **severidad**: `HIGH`
   - **cláusula o propiedad afectada**: `REQ-02.2`.
   - **qué dice el texto**: «WHEN un Visitante solicita un cálculo válido mediante la Página de cálculo». «Cálculo válido» no está definido: puede ser el texto que escribe el Visitante o la Solicitud válida que arma el script. Tampoco se dice qué hace la página con entradas habituales en el locale del producto (coma decimal `"100,50"`, separador de miles, espacios al inicio o al final). Según la lectura, esas entradas se normalizan, se envían tal cual y reciben `422`, o se bloquean en el navegador.
   - **cómo corregirlo**: definir el disparador como «WHEN el Visitante envía desde la Página de cálculo un Neto cuyo texto cumple la regex de la Solicitud válida y una Tasa del selector». Declarar explícitamente si la página transforma la entrada (y cómo) o la envía sin cambios.

6. **severidad**: `HIGH`
   - **cláusula o propiedad afectada**: Errores `500` (sin cláusula); checklist «¿Hay formato de error único?».
   - **qué dice el texto**: ninguna cláusula define la respuesta ante una falla no controlada. La fila del checklist enumera «`404`, `405`, `413` y `422`» y omite el `500`. `security-policies.md` §2.6 exige que el `500` lleve `correlation_id` en el encabezado y en el cuerpo. El diseño lo incluye en la tabla de errores (`INTERNAL_SERVER_ERROR`), pero la estrategia de pruebas de integración no lo prueba.
   - **cómo corregirlo**: agregar «IF ocurre una falla no controlada, THEN THE Sistema SHALL responder `500` con un Problema sanitizado de `code` `INTERNAL_SERVER_ERROR`, sin detalle interno y con `X-Correlation-ID`». Incluir `500` en la fila del checklist y un test de integración que fuerce una excepción en el servicio.

7. **severidad**: `HIGH`
   - **cláusula o propiedad afectada**: Glosario «Solicitud inválida» («espacios») frente a «Solicitud válida».
   - **qué dice el texto**: la Solicitud inválida incluye «espacios» sin decir dónde. La Solicitud válida no prohíbe blancos entre tokens JSON. `{"neto": "100.00", "tasa": "21"}`, que es lo que produce `json.dumps` de Python por defecto, es válida según una definición e inválida según la otra si «espacios» se aplica al cuerpo. El checklist habla de blancos solo dentro de los valores.
   - **cómo corregirlo**: escribir «espacios dentro de los valores de `neto` o `tasa`» y declarar que el blanco JSON insignificante entre tokens (RFC 8259) está permitido. Si no se permite, declararlo y agregar un test con un cuerpo con blancos entre tokens.

8. **severidad**: `MEDIUM`
   - **cláusula o propiedad afectada**: `REQ-01.1`.
   - **qué dice el texto**: «SHALL producir cada Resultado de cálculo según las definiciones de Neto, Tasa, IVA y Total». La cláusula agrupa cuatro resultados distintos (redondeo mitad hacia arriba del IVA, Total como suma, formato de dos decimales de `neto`, `iva` y `total`, y conservación de la representación de `tasa`). «Producir» no tiene una interfaz observable.
   - **cómo corregirlo**: dividirla en cláusulas atómicas observables sobre la respuesta `200`, por ejemplo: «… `iva` SHALL ser `Neto × Tasa / 100` redondeado a 2 decimales con ROUND_HALF_UP»; «… `total` SHALL ser `neto + iva`»; «… `neto`, `iva` y `total` SHALL tener exactamente dos decimales»; «… `tasa` SHALL ser idéntico al string recibido».

9. **severidad**: `MEDIUM`
   - **cláusula o propiedad afectada**: Respuestas `404` y `405`; checklist «¿Se exponen `/docs` o `/openapi.json`?».
   - **qué dice el texto**: `404` para rutas inexistentes, `405` para métodos no permitidos y «esas rutas deben responder `404`» para `/docs` y `/openapi.json` solo aparecen en el glosario y en una celda del checklist. El disparador de `REQ-01.3` («la API de cálculo recibe una Solicitud inválida») no cubre una ruta inexistente. Los tests de `404`, `405` y documentación desactivada no tienen una cláusula a la cual trazarse.
   - **cómo corregirlo**: agregar cláusulas EARS propias: «IF la ruta no existe (incluidas `/docs`, `/redoc`, `/openapi.json` y `/health`), THEN … `404` `ROUTE_NOT_FOUND`» e «IF el método no está permitido en una ruta existente, THEN … `405` `METHOD_NOT_ALLOWED`».

10. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Glosario «Problema sanitizado».
    - **qué dice el texto**: la definición pide `type`, `title`, `status`, `code` y `correlation_id`, pero no fija el media type (`application/problem+json` según RFC 7807), ni los valores de `type` y `title`, ni los de `code` (solo el diseño los define). Tampoco dice si el conjunto de miembros es cerrado, así que `detail` o `instance` podrían aparecer.
    - **cómo corregirlo**: definir el `Content-Type` `application/problem+json`, el conjunto exacto de miembros (sin `detail` ni `instance`) y una tabla en requisitos `status → code → type → title` con textos constantes.

11. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Glosario «Problema sanitizado» (regla de no reflexión).
    - **qué dice el texto**: prohíbe copiar «valores recibidos, nombres de miembros recibidos, encabezados recibidos ni detalles internos». No menciona el path, los nombres y valores de los parámetros de query ni el método. Un `404` con `instance: "/docs<script>"` o un `422` que nombre el parámetro de query recibido cumpliría el texto literal. La prueba del diseño pone el marcador solo en los campos del cuerpo.
    - **cómo corregirlo**: ampliar la regla a «ningún dato de la solicitud (path, query, método, encabezados, cuerpo)». Agregar tests con un marcador en el path de un `404`, en el nombre y en el valor de un parámetro de query, y en un encabezado.

12. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Correlación en respuestas no error (glosario «Problema sanitizado», checklist «¿Cómo se trata la correlación?», diseño «Successful response»).
    - **qué dice el texto**: el checklist dice que el servidor genera un `correlation_id` «por respuesta» y «lo devuelve en cuerpo y encabezado». El Resultado de cálculo solo tiene cuatro miembros, y la Página de cálculo es HTML. El requisito solo define la correlación para el Problema sanitizado. El diseño agrega `X-Correlation-ID` al `200` sin una cláusula que lo respalde, y `GET /` queda sin definir.
    - **cómo corregirlo**: aclarar en requisitos qué respuestas llevan `X-Correlation-ID` (todas, o solo los errores) y corregir el checklist: en un `200` el valor va solo en el encabezado. Agregar la cláusula correspondiente y su test.

13. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Glosario «Solicitud válida» (media type).
    - **qué dice el texto**: «usa el media type `application/json`». No dice si se aceptan parámetros (`application/json; charset=utf-8`) ni variaciones de mayúsculas (`Application/JSON`), que son equivalentes según RFC 9110. Muchos clientes envían el parámetro `charset`.
    - **cómo corregirlo**: definir la comparación: tipo y subtipo sin distinguir mayúsculas, y una lista cerrada de parámetros admitidos (por ejemplo, solo `charset=utf-8`), o «exactamente el valor `application/json` sin parámetros». Agregar tests para cada variante.

14. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Forma canónica de las rutas (checklist «¿Cuál es la forma canónica de identificadores?»).
    - **qué dice el texto**: la exclusión dice que «la Feature no usa identificadores de recursos», pero no define la forma canónica de las rutas propias. `/api/calculos-iva/` (barra final), `/API/calculos-iva` o `//api/calculos-iva` no tienen respuesta definida. FastAPI y Starlette usan `redirect_slashes=True` por defecto y responderían `307`, que no es ninguno de los códigos admitidos.
    - **cómo corregirlo**: declarar que solo `/` y `/api/calculos-iva` exactos existen y que cualquier variante (barra final, mayúsculas, barras dobles) responde `404` `ROUTE_NOT_FOUND`. Desactivar `redirect_slashes` en el diseño y agregar tests.

15. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Glosario «Resultado de cálculo», «Neto» y «Total».
    - **qué dice el texto**: «expresados siempre con dos decimales». No se fija el formato exacto (separador `.`, sin separador de miles, sin notación exponencial, sin signo ni ceros a la izquierda) ni si el objeto tiene exactamente esos cuatro miembros.
    - **cómo corregirlo**: definir que `neto`, `iva` y `total` cumplen `(?:0|[1-9][0-9]*)\.[0-9]{2}` completa y que el objeto tiene exactamente los miembros `neto`, `tasa`, `iva` y `total`.

16. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.2` (camino de error de la Página de cálculo).
    - **qué dice el texto**: solo se define el caso feliz. No hay cláusula para un Neto inválido en la página, para una respuesta `413` o `422` de la API, ni para una falla de red o un `500`. El diseño menciona «mensajes de error genéricos» sin requisito ni verificación.
    - **cómo corregirlo**: agregar «IF la API de cálculo responde un error o no responde, THEN THE Página de cálculo SHALL mostrar el mensaje genérico `<texto fijo>` mediante `textContent` y no mostrar IVA ni Total». Incluirlo en la verificación manual o en un test.

17. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.2` y su estrategia de verificación (checklist, CLR-02 y diseño «Manual demo»).
    - **qué dice el texto**: el resultado exige mostrar los valores «mediante `textContent`», un control contra XSS, pero la única verificación declarada es una demo manual en el navegador. Visualmente, `innerHTML` y `textContent` se ven igual, así que la demo no observa la parte distintiva de la cláusula.
    - **cómo corregirlo**: separar en dos cláusulas: «mostrar IVA y Total» (verificación manual) y «el script de la página no usa `innerHTML`, `outerHTML`, `insertAdjacentHTML` ni `document.write`» (verificable con un test que inspeccione el HTML servido por `GET /`).

18. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Checklist «¿Qué datos se registran en logs?» y diseño «Error Handling».
    - **qué dice el texto**: la definición excluye cuerpos, encabezados, tokens y datos personales. No menciona paths ni query strings, que el log de acceso de uvicorn y la telemetría nativa registran por defecto (`security-policies.md` §3.4). Como cualquier query recibe `422`, el valor recibido quedaría en los logs. No hay test declarado.
    - **cómo corregirlo**: agregar que no se registran query strings ni paths recibidos, que el log de acceso nativo se desactiva o se redacta, y una prueba con `caplog` que envíe un marcador en la query y verifique que no aparece.

19. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: User Story del Requirement 1 («para usar el resultado … en otra interfaz»); CORS y `OPTIONS`.
    - **qué dice el texto**: la historia de usuario anticipa el consumo desde otra interfaz, pero ni requisitos ni diseño dicen si la API acepta solicitudes de otro origen (CORS) ni qué responde un preflight `OPTIONS /api/calculos-iva`. Según la Precedencia sería `405`, lo que impide el uso desde otro sitio web.
    - **cómo corregirlo**: declarar en «fuera de alcance» que no se admite CORS y que `OPTIONS` responde `405`, o definir los orígenes, métodos y encabezados permitidos con su cláusula y su test.

20. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Checklist «¿Cada cláusula tiene estrategia de prueba?» frente a `design.md` «Correctness Properties»; `REQ-01.2` y `REQ-01.3`.
    - **qué dice el texto**: requisitos promete «pruebas … de propiedad» para `REQ-01.2`. El diseño dice «No se define propiedad para REQ-01.2 … REQ-01.3: … categorías finitas de rechazo». La partición válida/inválida de `neto` es un lenguaje regular sobre un espacio infinito de strings, y solo se verifica con ejemplos. `testing-tdd.md` §2 pide generadores del espacio válido **e inválido**.
    - **cómo corregirlo**: agregar `PROP-02`: «para todo string `s` (alfabeto completo, incluido Unicode), la API responde `200` si y solo si `s` cumple la regex completa y `0 < s ≤ 1000000.00`; en otro caso responde `422` y la respuesta no contiene `s`». Usar `st.from_regex(..., fullmatch=True)` combinado con `st.text()`. Otra opción es corregir el checklist para que coincida con el diseño.

21. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `PROP-01` (estrategia).
    - **qué dice el texto**: la estrategia genera centavos sobre `1..100000000` sin dirigir casos al empate de redondeo. El empate (`neto_centavos × pb ≡ 5000 mod 10000`) es lo único que distingue ROUND_HALF_UP del ROUND_HALF_EVEN que `decimal` usa por defecto. Con una distribución uniforme, los valores donde ambas reglas difieren son el 0,5 % de los netos para 21 % y 27 %, y el 0,25 % para 10,5 %. La probabilidad de no detectar ese error es de alrededor de 43 % con 200 ejemplos y 12 % con 500. Hypothesis no sigue una distribución uniforme, pero la estrategia declarada no garantiza el caso.
    - **cómo corregirlo**: agregar una segunda estrategia que genere empates (`n = 100k + 50` para 21 % y 27 %, `n = 200k + 100` para 10,5 %), o `@example` fijos (`0.50`/21, `1.00`/10.5, `0.50`/27, más los límites `0.01` y `1000000.00`). Listar esos casos en los tests unitarios.

22. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `PROP-01` (dominio frente a `REQ-01.1`).
    - **qué dice el texto**: la propiedad verifica solo `calcular_iva` sobre `Decimal` construidos desde centavos y compara IVA y Total numéricamente. `REQ-01.1` también exige el formato de dos decimales y que `tasa` conserve su representación. Una comparación numérica de `Decimal` ignora la escala (`Decimal("21") == Decimal("21.00")`). Las representaciones de entrada aceptadas (`"100"`, `"100.5"`) y su conversión a string de salida solo se cubren con ejemplos.
    - **cómo corregirlo**: extender la propiedad, o agregar una, sobre `calcular` (DTO) o sobre la API, generando `neto` como string desde la regex válida. Verificar igualdad **de strings** con el modelo de centavos formateado (`f"{c // 100}.{c % 100:02d}"`) para `neto`, `iva` y `total`, y `tasa` idéntica a la recibida.

23. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.1` y glosario «Página de cálculo».
    - **qué dice el texto**: «responder `200` con la Página de cálculo», definida como un recurso «con controles para introducir un Neto, seleccionar una Tasa y consultar el cálculo». No se fija el `Content-Type` (`text/html; charset=utf-8`), qué elementos o identificadores deben existir, que el selector tenga exactamente tres opciones, ni la ausencia de recursos externos. Esto último está en `product.md` y en el diseño, no en el requisito. El test de integración no tiene un criterio objetivo.
    - **cómo corregirlo**: definir el `Content-Type`, los controles por rol o identificador (`input` de Neto, `select` con exactamente `21`, `10.5` y `27`, botón) y «sin referencias a URLs externas». Así el test de integración puede afirmarlos.

24. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-02.1` (variantes de `GET /`).
    - **qué dice el texto**: no se define qué pasa con `HEAD /` (Starlette lo admite automáticamente en rutas `GET` y respondería `200`, no `405`) ni con `GET /` con query string.
    - **cómo corregirlo**: declarar si `HEAD /` responde `200` sin cuerpo o `405`, y si la query en `GET /` se ignora o se rechaza.

25. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Glosario «Solicitud válida» (codificación y ASCII).
    - **qué dice el texto**: el valor de `neto` «es un string ASCII», pero no se dice si la regla se aplica a los bytes del cuerpo o al valor ya decodificado. Quedan sin definir los escapes JSON (`"\u0031\u0030"` decodifica a `"10"`), el BOM UTF-8 y los cuerpos que no están en UTF-8.
    - **cómo corregirlo**: fijar que el cuerpo es UTF-8 sin BOM y que la regex se aplica al valor decodificado (o prohibir los escapes `\u`). Agregar tests para cada caso.

26. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Checklist «¿Qué revelan los encabezados de respuesta?».
    - **qué dice el texto**: «no expone versiones de dependencias ni del servidor». Eso permite `server: uvicorn` (identidad sin versión), que uvicorn envía por defecto, aunque `checklist-transversal.md` §9 pregunta también por el servidor. No hay una cláusula EARS ni un test declarado en el diseño.
    - **cómo corregirlo**: escribir «las respuestas no incluyen los encabezados `Server` ni `X-Powered-By`», convertirlo en cláusula y agregar un test de integración sobre `200`, `404` y `422`.

27. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Respuesta `405`.
    - **qué dice el texto**: no se define si el `405` incluye el encabezado `Allow` (que RFC 9110 exige) ni su valor.
    - **cómo corregirlo**: declarar `Allow: POST` en `405` de `/api/calculos-iva` y `Allow: GET` (o `GET, HEAD`) en `/`.

28. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Checklist «¿Las propiedades usan un oráculo independiente?» frente a `PROP-01`.
    - **qué dice el texto**: requisitos anuncia «un modelo Decimal de referencia … con al menos 100 ejemplos». El diseño usa un modelo de enteros de centavos con 200 ejemplos en CI y 500 en Gate.
    - **cómo corregirlo**: alinear el checklist con el diseño («modelo entero de centavos; perfiles `ci` 200 y `gate` 500»).

29. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `PROP-01` (límites del dominio).
    - **qué dice el texto**: «número entero de centavos entre `1` y `100000000`». No se dice si los límites son inclusivos. Una estrategia exclusiva dejaría fuera `0.01` y `1000000.00`, que sí son válidos.
    - **cómo corregirlo**: escribir «de `1` a `100000000`, ambos inclusive» (`st.integers(min_value=1, max_value=100_000_000)`) y fijar ambos límites con `@example`.

30. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Checklist «¿Qué variables y secretos requiere la Feature?».
    - **qué dice el texto**: excluye variables propias y deja «la configuración de plataforma fuera de alcance». `tech.md` declara `DI_JWT_SECRET` obligatoria y `main.py` arranca con `Settings.desde_entorno()`. No queda claro si la demo exige un secreto JWT que no usa, ni qué pasa al arrancar sin él.
    - **cómo corregirlo**: declarar si `DI_JWT_SECRET` y `DI_DATABASE_URL` siguen siendo obligatorias para arrancar esta app, o que `Settings` no las exige en la demo.

31. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `design.md` «Components and Interfaces» frente a `structure.md` §2.3.
    - **qué dice el texto**: el router «invoca servicio» sin indicar cómo lo obtiene. `structure.md` exige que `presentation/` obtenga los servicios desde `wiring.py`, y `wiring.py` no figura en la tabla de componentes.
    - **cómo corregirlo**: agregar `src/demo_iva/wiring.py` (MOD) a la tabla, o declarar que el servicio puro se importa directamente porque no tiene dependencias y que la excepción está aceptada.

32. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Glosario «Solicitud inválida» (query «vacío»).
    - **qué dice el texto**: «cualquier parámetro de query, vacío o repetido». No dice si `POST /api/calculos-iva?` (signo `?` sin parámetros) cuenta como query.
    - **cómo corregirlo**: definir que la presencia del carácter `?` en el target de la solicitud, aun sin parámetros, la vuelve inválida (o lo contrario). Agregar el test.

**Total**: `CRITICAL` 2 · `HIGH` 5 · `MEDIUM` 16 · `LOW` 9
