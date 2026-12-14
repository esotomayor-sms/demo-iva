# Auditoría independiente de especificación — `FEAT-001` Cálculo de IVA

- **Documentos auditados**: `requirements.md` v1.4.1, `design.md` (trazado a v1.4.1).
- **Políticas consideradas**: `.kiro/steering/product.md` (incluida §6 «Decisiones de la demo», que prevalece), `security-policies.md`, `tech.md`, `structure.md`, `testing-tdd.md`, `progress-protocol.md` y `checklist-transversal.md`.
- **Recorrido**: glosario, `REQ-01.1` a `REQ-03.5` en orden, `PROP-01` y preguntas transversales. No se modificó ningún archivo de la spec.

## Tabla de precedencia (operación única: cualquier solicitud HTTP)

| Orden | Regla | Código | Cláusula |
| :---: | --- | :---: | --- |
| 1 | Falla no controlada antes de decidir el tamaño del cuerpo, si el Sistema «puede formar una respuesta» | `500 INTERNAL_SERVER_ERROR` | `REQ-03.4` |
| 2 | Cuerpo de más de 1024 bytes (en toda ruta y método) | `413 REQUEST_BODY_TOO_LARGE` | `REQ-01.6` |
| 2a | Falla no controlada después de decidir el `413` | `413` (no se reemplaza) | `REQ-03.5` |
| 3 | Falla no controlada después de decidir cuerpo ≤ 1024 y antes de enviar | `500 INTERNAL_SERVER_ERROR` | `REQ-03.2` |
| 4 | Path que no es Ruta exacta | `404 ROUTE_NOT_FOUND` | `REQ-03.1` |
| 5 | Método no permitido sobre Ruta exacta (incluido `OPTIONS`) | `405 METHOD_NOT_ALLOWED` | `REQ-01.8`, `REQ-01.9` |
| 6 | `POST /api/calculos-iva` con Solicitud de cálculo inválida | `422 INVALID_CALCULATION_REQUEST` | `REQ-01.7` |
| 7 | `POST /api/calculos-iva` válida | `200` Resultado de cálculo | `REQ-01.1` a `REQ-01.5` |
| 7 | `GET /` | `200` Página de cálculo | `REQ-02.1` |

Autenticación, autorización, existencia de recurso, estado y conflicto no aplican: están excluidos en «Fuera de alcance» y en `product.md` §6. El orden de la tabla es coherente con el glosario («Precedencia de solicitud»), el checklist resuelto, `CLR-03` y el diseño. Los hallazgos 1, 2, 3, 5, 6, 7, 8, 13 y 23 aparecen porque las cláusulas de los niveles 4 a 7 no excluyen la condición del nivel 1. Los hallazgos 28 y 44 cubren combinaciones que ninguna cláusula resuelve.

## Hallazgos

### Cláusulas

1. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-01.1` frente a `REQ-03.4`
   **qué dice el texto**: `REQ-01.1` se dispara con «una Solicitud de cálculo válida y no ocurre una falla no controlada **después** de decidir que el cuerpo no supera 1024 bytes». No excluye una falla anterior a esa decisión. Ante una solicitud válida con una falla previa a la decisión de tamaño, la condición de `REQ-01.1` se cumple (no hubo falla posterior), así que la cláusula exige un Resultado con `iva`, mientras `REQ-03.4` exige `500` con Problema sanitizado. Las condiciones se solapan y el resultado observable cambia.
   **cómo corregirlo**: agregar a la condición «y no ocurre una falla no controlada antes de decidir el tamaño del cuerpo», como ya hace `REQ-01.6`. También sirve definir en el glosario un término único (p. ej. «Solicitud sin falla no controlada») que cubra ambos momentos y usarlo en todas las cláusulas.

2. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-01.2` frente a `REQ-03.4`
   **qué dice el texto**: tiene la misma condición incompleta que `REQ-01.1`. Exige un Resultado con `total` = `neto` + `iva` en el mismo escenario en que `REQ-03.4` exige un `500`.
   **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

3. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-01.3` frente a `REQ-03.4`
   **qué dice el texto**: «WHEN … Solicitud de cálculo válida y no ocurre una falla no controlada después de decidir … SHALL responder `200`». Con una falla anterior a la decisión de tamaño, `REQ-01.3` exige `200` y `REQ-03.4` exige `500` para el mismo estímulo.
   **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

4. **severidad**: `LOW`
   **cláusula o propiedad afectada**: `REQ-01.3` (y glosario «Resultado de cálculo»)
   **qué dice el texto**: «responder `200` con un Resultado de cálculo». El requisito no fija el `Content-Type` de la respuesta exitosa de la API. Solo el diseño dice `application/json`, mientras que `REQ-02.1` sí lo fija para la Página.
   **cómo corregirlo**: declarar en el glosario que el Resultado de cálculo se entrega con `Content-Type: application/json` (con o sin `charset`, lo que se decida), o agregar una cláusula atómica para ese encabezado.

5. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-01.4` frente a `REQ-03.4`
   **qué dice el texto**: tiene la misma condición incompleta. Exige `neto` formateado en el Resultado cuando `REQ-03.4` exige un Problema `500`.
   **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

6. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-01.5` frente a `REQ-03.4`
   **qué dice el texto**: tiene la misma condición incompleta. Exige `tasa` idéntica en el Resultado cuando `REQ-03.4` exige un Problema `500`.
   **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

7. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-01.7` frente a `REQ-03.4`
   **qué dice el texto**: «IF `POST /api/calculos-iva` recibe una Solicitud de cálculo inválida y no ocurre una falla no controlada después de decidir … THEN `422`». Con una falla anterior a la decisión de tamaño exige `422`, y `REQ-03.4` exige `500`.
   **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

8. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-01.8` frente a `REQ-03.4`
   **qué dice el texto**: «IF … usa un método distinto del permitido sobre una Ruta exacta y no ocurre una falla no controlada después de decidir … THEN `405`». Con una falla anterior a la decisión de tamaño exige `405`, y `REQ-03.4` exige `500`.
   **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

9. **severidad**: `LOW`
   **cláusula o propiedad afectada**: `REQ-01.8`
   **qué dice el texto**: «responder `405` con el Problema sanitizado `METHOD_NOT_ALLOWED`». No dice si la respuesta lleva el encabezado `Allow`, que RFC 9110 §15.5.6 exige en un `405`. El diseño tampoco lo menciona.
   **cómo corregirlo**: definir si el `405` incluye `Allow: GET` en `/` y `Allow: POST` en `/api/calculos-iva`, o excluirlo explícitamente.

10. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-01.8`
    **qué dice el texto**: todo método distinto del permitido recibe `405` «con el Problema sanitizado». Eso incluye `HEAD /`, pero una respuesta a `HEAD` no puede llevar cuerpo (RFC 9110 §9.3.2). Para ese método la cláusula no se puede cumplir tal como está escrita.
    **cómo corregirlo**: aclarar que para `HEAD` se envían el estado `405`, los encabezados del Problema y `X-Correlation-ID`, sin cuerpo. Otra opción es decidir que `HEAD /` se admite como `GET /` sin cuerpo.

11. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.9`
    **qué dice el texto**: «SHALL responder sin encabezados CORS **y** tratar `OPTIONS` según `REQ-01.8`». Tiene dos resultados distintos en una cláusula: la ausencia de encabezados CORS en toda respuesta con `Origin` y el `405` para `OPTIONS`. El segundo además repite lo que ya dice `REQ-01.8`.
    **cómo corregirlo**: dejar `REQ-01.9` solo con «responder sin los encabezados `Access-Control-*`» y, si se quiere una cláusula explícita para el preflight, crear otra: «WHEN una solicitud `OPTIONS` con `Origin` y `Access-Control-Request-Method` llega a una Ruta exacta …, SHALL responder `405` con `METHOD_NOT_ALLOWED`».

12. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-01.9`
    **qué dice el texto**: «WHERE una solicitud contiene un encabezado `Origin`». En EARS, `WHERE` se reserva para características opcionales del producto. La presencia de un encabezado es un evento de la solicitud.
    **cómo corregirlo**: reescribir con `WHEN una solicitud contiene un encabezado Origin …`.

13. **severidad**: `CRITICAL`
    **cláusula o propiedad afectada**: `REQ-02.1` frente a `REQ-03.4`
    **qué dice el texto**: «WHEN `GET /` recibe un cuerpo de como máximo 1024 bytes y no ocurre una falla no controlada después de decidir … SHALL responder `200` con la Página». Con una falla anterior a la decisión de tamaño exige `200`, y `REQ-03.4` exige `500`.
    **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

14. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.1` (y checklist «¿Qué pasa con query desconocida, repetida o vacía?»)
    **qué dice el texto**: el cierre del checklist solo cubre la API («la API de cálculo no admite query»). Para `GET /?x=1`, `GET /?` o una query repetida no hay cláusula ni exclusión. Solo se deduce de «La query no forma parte del path» que la Página responde `200`.
    **cómo corregirlo**: declarar explícitamente que `GET /` ignora cualquier query y responde según `REQ-02.1`, o definir otro código.

15. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.1` (glosario «Página de cálculo»)
    **qué dice el texto**: la Página tiene «un selector de Tasa», pero el requisito no fija sus opciones ni sus `value`. Solo el diseño dice «un `select` con exactamente `21`, `10.5` y `27`». `REQ-02.4` envía `select.value` literalmente, así que con otros `value` (p. ej. `21%`) la API rechazaría cualquier cálculo hecho desde la Página y el requisito seguiría cumpliéndose.
    **cómo corregirlo**: agregar al glosario o a una cláusula que el selector ofrece exactamente tres opciones con `value` `21`, `10.5` y `27`, y en qué orden o con cuál preseleccionada.

16. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-02.1`
    **qué dice el texto**: no define el contenido inicial de `#iva`, `#total` y `#error-calculo` al cargar la Página, antes de la primera consulta.
    **cómo corregirlo**: declarar que los tres elementos se entregan vacíos en el HTML inicial, o el contenido que corresponda.

17. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.2` a `REQ-02.4` («activa el control de consulta»)
    **qué dice el texto**: no define qué es «activar» el control: clic, `Enter` en el campo de Neto o envío de un `form`. Si el botón está dentro de un `<form>` sin cancelar el envío por defecto, la activación provoca además una navegación del navegador. `REQ-02.2` («exactamente una solicitud `POST`») no la prohíbe.
    **cómo corregirlo**: definir en el glosario los eventos que cuentan como activación y agregar que la activación no provoca navegación ni ninguna otra solicitud aparte del `POST`.

18. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.2`, `REQ-02.5` a `REQ-02.9` (concurrencia en la Página)
    **qué dice el texto**: cada activación envía una solicitud, pero no se dice qué pasa si el Visitante activa el control de nuevo antes de recibir la respuesta anterior. Las respuestas pueden llegar en otro orden, y la Página mostraría el IVA y el Total de una consulta vieja junto a los valores nuevos del campo. Eso choca con el objetivo de negocio, que es mostrar el Total correcto.
    **cómo corregirlo**: agregar una cláusula, p. ej. «IF la Página recibe la respuesta de una solicitud que no es la última enviada, THEN SHALL ignorarla», o deshabilitar el control mientras hay una solicitud pendiente. Otra opción es declarar el caso fuera de alcance.

19. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-02.2`
    **qué dice el texto**: en una sola cláusula exige cantidad (exactamente una), método, ruta, ausencia de query, un único `Content-Type` y un cuerpo que sea un objeto JSON. Son resultados que se verifican por separado, mientras `REQ-02.3` y `REQ-02.4` sí están separadas.
    **cómo corregirlo**: separar al menos la cantidad de solicitudes por activación de la forma de la solicitud (método, ruta y query, por un lado, y encabezado y tipo de cuerpo, por otro).

20. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.5`, `REQ-02.6`, `REQ-02.7` (glosario «Falla de red»)
    **qué dice el texto**: las cláusulas cubren «un Resultado de cálculo con estado `200`» y «un estado distinto de `200` o una Falla de red», y la Falla de red se define como un rechazo «antes de recibir una respuesta HTTP». No hay cláusula para un `200` cuyo cuerpo no es un Resultado de cálculo, ni para una lectura del cuerpo que falla después de recibir los encabezados (conexión cortada o JSON ilegible). En esos casos la Página puede dejar resultados viejos o ningún mensaje.
    **cómo corregirlo**: ampliar la condición de error: «IF la Página recibe un estado distinto de `200`, un `200` cuyo cuerpo no es un Resultado de cálculo, o detecta una Falla de red (incluida la lectura del cuerpo) …».

21. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.7`
    **qué dice el texto**: tiene dos condiciones (estado distinto de `200` o Falla de red) y dos resultados (vaciar `#iva` y vaciar `#total`). Los casos de éxito sí están separados en `REQ-02.5` y `REQ-02.6`.
    **cómo corregirlo**: separar en una cláusula por elemento y, si se mantiene la disyunción, darle nombre en el glosario (p. ej. «Respuesta fallida») para que sea una sola condición.

22. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-02.8`
    **qué dice el texto**: tiene dos disparadores distintos (un estado HTTP distinto de `200` y una Falla de red) que se prueban por separado.
    **cómo corregirlo**: usar el mismo término único propuesto en el hallazgo 21, o separar en dos cláusulas.

23. **severidad**: `CRITICAL`
    **cláusula o propiedad afectada**: `REQ-03.1` frente a `REQ-03.4`
    **qué dice el texto**: «IF … usa un path que no es una Ruta exacta y no ocurre una falla no controlada después de decidir … THEN `404`». Con una falla anterior a la decisión de tamaño exige `404`, y `REQ-03.4` exige `500`.
    **cómo corregirlo**: agregar la exclusión de la falla previa a la decisión de tamaño en la condición.

24. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.1` (glosario «Ruta exacta»)
    **qué dice el texto**: «un path que coincide byte a byte con `/` o `/api/calculos-iva`». No dice si la comparación se hace sobre el path crudo o sobre el decodificado. `/api/calculos%2Diva` decodifica a `/api/calculos-iva`. En ASGI, `scope["path"]` llega decodificado y `raw_path` no, así que según cuál se use la respuesta es `404` o `200`/`405`/`422`.
    **cómo corregirlo**: declarar que la comparación se hace sobre el path crudo (`raw_path`), sin decodificar porcentajes, y que cualquier codificación porcentual da `404`. Si se prefiere lo contrario, declararlo así.

25. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-03.2` (y las cláusulas con «antes de enviar la respuesta»)
    **qué dice el texto**: «antes de enviar una respuesta». No dice si se refiere a antes de empezar a enviar (encabezados) o antes de terminar. Una falla después de enviar los encabezados de un `200` ya no se puede convertir en `500`.
    **cómo corregirlo**: definir «enviar la respuesta» como el envío del inicio de la respuesta (estado y encabezados) y declarar qué pasa con una falla posterior (p. ej. cerrar la conexión sin completar el cuerpo).

26. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.3`
    **qué dice el texto**: «SHALL incluir un Identificador de correlación en cada respuesta». Por la definición del glosario, la cláusula exige cuatro resultados: el encabezado `X-Correlation-ID` en toda respuesta, el miembro `correlation_id` igual al encabezado en los Problemas, un valor nuevo por respuesta y que se ignore el `X-Correlation-ID` entrante. Ninguno de esos resultados está escrito en la cláusula misma.
    **cómo corregirlo**: separar en cláusulas atómicas: encabezado presente en toda respuesta, igualdad entre `correlation_id` y el encabezado en los Problemas, y un `X-Correlation-ID` entrante que no se refleja.

27. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.3` y checklist «¿Hay formato de error único?»
    **qué dice el texto**: «cada respuesta» lleva correlación, y los errores definidos son solo `404`, `405`, `413`, `422` y `500`. Las respuestas que emite el servidor HTTP antes de llegar a la aplicación quedan sin cubrir: `400` por solicitud HTTP malformada, `431` por encabezados demasiado grandes o URI demasiado larga. Esas respuestas no tienen `X-Correlation-ID` ni el formato de Problema sanitizado, así que `REQ-03.3` no se puede cumplir para ellas.
    **cómo corregirlo**: limitar el alcance a «toda respuesta emitida por la aplicación» y declarar fuera de alcance las respuestas que genera el servidor ASGI ante HTTP inválido. Si se quieren cubrir, especificar su código y formato.

28. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.4`
    **qué dice el texto**: «IF ocurre una falla no controlada antes de … y el Sistema de cálculo de IVA **puede formar una respuesta**». La condición no es observable, porque un test no puede determinar si el Sistema «puede» formar una respuesta. Ninguna cláusula ni exclusión dice qué ocurre cuando no puede.
    **cómo corregirlo**: eliminar la condición o definirla de forma observable. Agregar una exclusión explícita: «si no es posible formar una respuesta, el comportamiento (p. ej. cierre de conexión) queda fuera de alcance».

29. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.4` frente a `REQ-03.3` y el glosario «Problema sanitizado»
    **qué dice el texto**: `REQ-03.4` exige un Problema sanitizado, que tiene obligatoriamente `correlation_id`, para una falla anterior a la decisión de tamaño. El diseño (paso 2) dice «con el identificador de correlación **disponible**», lo que admite que el identificador no exista todavía, por ejemplo si la falla ocurre en el middleware de contexto o al generar el UUID. En ese caso no queda definido qué valor llevan `X-Correlation-ID` y `correlation_id`.
    **cómo corregirlo**: definir que el handler final genera un identificador si todavía no existe, de modo que todo `500` lo lleve, y quitar «disponible» del diseño.

### Propiedades y verificación

30. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `PROP-01` frente a `REQ-01.1` y `REQ-01.2`
    **qué dice el texto**: «el **cálculo de dominio** produce un IVA y un Total que coinciden con un modelo de referencia». `REQ-01.1` y `REQ-01.2` hablan de los miembros `iva` y `total` de la **respuesta** de la API, que son strings. La propiedad no cubre el paso string → `Decimal` → string (conversión de `neto` y formateo del DTO), que es justamente donde se pierden o se agregan centavos. Esa parte queda solo con ejemplos de integración.
    **cómo corregirlo**: agregar una propiedad a nivel de API (o del servicio con DTO) que genere el string `neto` y la `tasa`, y verifique `iva`, `total` y `neto` de la respuesta contra el oráculo de centavos. Con eso `REQ-01.4` también queda cubierta por una propiedad.

31. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `PROP-01` (estrategia)
    **qué dice el texto**: «Netos válidos representados por enteros de 1 a 100000000 centavos». La estrategia construye cada Neto desde centavos, así que solo produce valores con dos decimales. La API acepta y convierte `neto` con cero, uno o dos decimales (`"100"`, `"100.0"`, `"100.00"`), lo que da `Decimal` con exponente 0, -1 o -2. La estrategia es más estrecha que el dominio real de entrada del cálculo y por eso es una propiedad débil según `testing-tdd.md` §2.
    **cómo corregirlo**: generar el Neto como string que cumpla la expresión regular, con 0, 1 o 2 decimales y todo el rango, y derivar los centavos del oráculo a partir de ese string. Así se cubren todas las escalas.

32. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.7` y `PROP-01` (espacio inválido)
    **qué dice el texto**: la validación de `neto` y `tasa` (expresión regular, rango, ASCII, tipos) se cubre solo con «categorías de `422`» en integración. `testing-tdd.md` §2 pide generadores que representen el espacio válido **e inválido** «incluyendo decimales extremos, strings Unicode». Ninguna propiedad verifica que todo string fuera del lenguaje de la expresión regular, o fuera de rango, reciba `422`, y que todo string dentro reciba `200`.
    **cómo corregirlo**: declarar una `PROP-02` de frontera de validación, con generadores de strings arbitrarios (Unicode, blancos, signos, exponentes, saltos de línea finales) y un oráculo propio de la expresión regular y el rango.

33. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.2` a `REQ-02.9` (verificación declarada)
    **qué dice el texto**: la evidencia automatizada es «inspección estática … esta evidencia no ejecuta JavaScript», y la conducta en navegador es «manual … fuera de la suite automatizada». Una inspección estática no puede probar conducta de ejecución, como «exactamente una solicitud por activación», el vaciado ante una Falla de red o que el string recibido llegue a `textContent`. El objetivo de negocio («mostrar un Total que siempre sea igual al Neto más el IVA») depende de esa conducta, y ningún test automatizado la ejecuta.
    **cómo corregirlo**: declarar una verificación ejecutable (p. ej. correr el script en un entorno DOM con un `fetch` simulado), lo que requiere agregar la dependencia en `tech.md`. Si no, registrar en el checklist que esas cláusulas se aceptan con evidencia estática más manual y que esa limitación queda aprobada por el cliente.

### Transversales

34. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: glosario «Solicitud de cálculo válida» e «inválida» (`Content-Type`)
    **qué dice el texto**: la válida «usa exactamente un encabezado `Content-Type` con el **valor** `application/json`». La inválida habla de un «**media type** ausente o distinto de `application/json`». No queda claro si `application/json; charset=utf-8` o `Application/JSON` son válidos: el media type coincide (RFC 9110 lo trata sin distinguir mayúsculas), pero el valor del encabezado no.
    **cómo corregirlo**: definir si se compara el valor completo del encabezado byte a byte o el media type sin parámetros y sin distinguir mayúsculas, y qué parámetros se admiten.

35. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: glosario «Solicitud de cálculo válida» (codificación del cuerpo)
    **qué dice el texto**: se mencionan «errores de decodificación UTF-8», pero no se exige que el cuerpo esté en UTF-8 ni se dice qué pasa con un BOM. `json.loads(bytes)` de Python acepta UTF-8 con BOM y también UTF-16 y UTF-32 sin error. Un cuerpo en UTF-16 con el mismo contenido podría resultar válido o inválido según la implementación.
    **cómo corregirlo**: declarar que el cuerpo debe ser UTF-8 sin BOM y que cualquier otra codificación, BOM incluido, es una Solicitud de cálculo inválida.

36. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: glosario «Solicitud de cálculo válida» (escapes JSON)
    **qué dice el texto**: las reglas de ASCII, espacios y expresión regular no dicen si se aplican al texto crudo o al valor JSON ya decodificado. `{"neto":"\u0031\u0030\u0030","tasa":"21"}` o una clave escrita como `"\u006eeto"` son ASCII crudo y, una vez decodificados, son valores válidos.
    **cómo corregirlo**: declarar si las reglas se aplican después de decodificar el JSON (y los escapes se aceptan) o si cualquier escape `\u` en nombres o valores vuelve inválida la solicitud.

37. **severidad**: `LOW`
    **cláusula o propiedad afectada**: glosario «Solicitud de cálculo inválida» («cualquier parámetro de query, vacío…»)
    **qué dice el texto**: `POST /api/calculos-iva?`, con `?` y sin parámetros, tiene un componente de query vacío según RFC 3986. En ASGI, `query_string` es `b""` tanto con `?` como sin él, así que no se puede distinguir ni verificar.
    **cómo corregirlo**: definir «contiene query» como «el `query_string` recibido no está vacío» y declarar que `?` sin contenido equivale a no tener query.

38. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: glosario «Problema sanitizado»
    **qué dice el texto**: «objeto JSON con exactamente los miembros `type`, `title`, `status`, `code` y `correlation_id`». No fija el tipo JSON de `status` (número, como en RFC 7807, o string) ni el de `correlation_id`. Un test no puede fijar el contrato exacto.
    **cómo corregirlo**: declarar que `status` es un número entero JSON igual al estado HTTP y que los demás miembros son strings.

39. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: glosario «Identificador de correlación»
    **qué dice el texto**: «UUID opaco nuevo». No define versión ni forma canónica (minúsculas, guiones, sin llaves ni prefijo `urn:uuid:`). El checklist pide definir la forma canónica de cada identificador.
    **cómo corregirlo**: fijar, p. ej., «UUID versión 4 en forma canónica de 36 caracteres en minúsculas con guiones».

40. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: checklist transversal (configuración; `tech.md` §1 y `structure.md` `main.py`)
    **qué dice el texto**: el checklist resuelto no tiene ninguna fila sobre variables de entorno. `tech.md` declara `DI_JWT_SECRET` obligatoria y `DI_DATABASE_URL` opcional, y `main.py` arranca con `Settings.desde_entorno()`. La Feature excluye JWT y persistencia, pero no dice si la aplicación sigue exigiendo esas variables para arrancar ni qué pasa sin ellas.
    **cómo corregirlo**: agregar una fila al checklist que declare qué variables lee la aplicación para esta Feature, si `DI_JWT_SECRET` sigue siendo obligatoria y qué ocurre al arrancar sin ella o con un valor inválido. Otra opción es excluirlas explícitamente.

41. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: checklist «¿Qué datos se registran en logs?»
    **qué dice el texto**: «no registra cuerpos de solicitud, encabezados, tokens ni datos personales». No menciona path, query ni mensajes de excepción, que `security-policies.md` §3.4 señala como lo que registra la telemetría nativa del framework (el log de acceso del servidor registra path y query por defecto). El diseño dice «sin … mensajes de parseo ni detalles de excepciones **en las respuestas**», lo que no cubre los logs.
    **cómo corregirlo**: declarar si path y query se registran o no, que los mensajes de excepción no se registran con valores de entrada, y si el log de acceso del servidor queda desactivado.

42. **severidad**: `LOW`
    **cláusula o propiedad afectada**: checklist «¿Qué revelan los encabezados de respuesta?»
    **qué dice el texto**: «no expone versiones de dependencias ni del servidor». La pregunta del checklist cubre también la identidad del servidor. Un encabezado `server: uvicorn` no revela versión pero sí el servidor, y la respuesta no dice si se elimina.
    **cómo corregirlo**: declarar si se elimina el encabezado `Server` (y cualquier `X-Powered-By`) o si se acepta su presencia sin versión.

43. **severidad**: `LOW`
    **cláusula o propiedad afectada**: glosario «CORS desactivado» frente al diseño
    **qué dice el texto**: el requisito enumera solo `Access-Control-Allow-Origin`, `-Methods`, `-Headers` y `-Credentials`. El diseño dice «elimina cualquier encabezado CORS». `Access-Control-Expose-Headers` y `Access-Control-Max-Age` quedan fuera del requisito.
    **cómo corregirlo**: definir «encabezados CORS» como todo encabezado de respuesta cuyo nombre empieza con `Access-Control-`.

44. **severidad**: `LOW`
    **cláusula o propiedad afectada**: «Precedencia de solicitud» y `REQ-01.6` (falla a mitad de la lectura)
    **qué dice el texto**: no define qué pasa si el cliente corta la conexión o la lectura del cuerpo falla antes de llegar a 1025 bytes y antes de terminar. No queda claro si es una falla no controlada «antes de decidir el tamaño» (`500`) o no hay respuesta.
    **cómo corregirlo**: declarar que una desconexión del cliente durante la lectura termina la solicitud sin respuesta y queda fuera de alcance, o asignarle un código.

45. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `design.md` «Decisiones clave» y `presentation/schemas.py`
    **qué dice el texto**: el diseño confía la validación de formato a Pydantic v2 (`strict=True`, `extra="forbid"`) «sin normalizarlos», pero no declara cómo se garantiza la coincidencia completa de la expresión regular. El `pattern` de Pydantic no se ancla solo, y `security-policies.md` §3.1 registra como defecto recurrente las expresiones sin `fullmatch` o `\A…\Z`.
    **cómo corregirlo**: declarar en el diseño que la validación usa `re.fullmatch` (o `\A…\Z`), y que un test cubre `"100\n"`, `" 100"` y `"100 "`.

46. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `design.md` diagrama de secuencia frente a «Request lifecycle and precedence»
    **qué dice el texto**: el diagrama solo muestra los caminos `413`, `404`, `405`, `422` y `200`. Omite los dos caminos de `500` (antes y después de decidir el tamaño) que el ciclo de vida pone en primer y tercer lugar de precedencia.
    **cómo corregirlo**: agregar al diagrama las ramas de `500` previas y posteriores a la decisión de tamaño, y la del `413` que se mantiene ante una falla posterior.

## Preguntas transversales cerradas sin hallazgo

- **Acceso por objeto**: no hay recursos persistidos ni propietarios. La exclusión aparece en «Fuera de alcance», en el checklist y en `product.md` §6.
- **Idempotencia**: el `POST` no crea ni cambia estado. La exclusión es explícita en «Fuera de alcance» y en `product.md` §6, y `tech.md` §3.1 solo la exige a los `POST` que cambian estado.
- **Concurrencia y fallas de persistencia en el servidor**: no hay persistencia ni control de versiones. Ambos están excluidos explícitamente. La concurrencia en la Página es el hallazgo 18.
- **Errores que reflejan entradas**: el Problema sanitizado prohíbe `detail`, `instance` y todo dato de la solicitud, y el diseño lo verifica con marcadores en path, query, encabezados y cuerpo.
- **Tamaño máximo del cuerpo**: fijado en 1024 bytes, evaluado antes de ruta, método y contenido.
- **Secretos en errores y logs**: la Feature no maneja secretos propios. Lo pendiente sobre variables de entorno es el hallazgo 40.
- **Definiciones de texto, blanco y «ahora»**: el largo máximo de `neto` queda fijado por la expresión regular y `tasa` es una lista cerrada. Los blancos dentro de los valores invalidan la solicitud y el blanco JSON entre tokens está permitido. No hay instantes, y eso está excluido explícitamente.
- **Autenticación y `Authorization`**: están excluidos, y el checklist declara que `Authorization` no altera las respuestas.
- **`PROP-01` como invariante**: cuantifica sobre todo el rango de centavos y las tres Tasas, así que no es un ejemplo. Cita `REQ-01.1` y `REQ-01.2`, y el oráculo `(neto_centavos × tasa_en_puntos_base + 5000) // 10000` es correcto para mitad hacia arriba con valores positivos.

**Total**: `CRITICAL` 9 · `HIGH` 0 · `MEDIUM` 23 · `LOW` 14
