# Auditoría independiente de especificación — `FEAT-001` (requirements v1.3.0, snapshot `7c52f88`)

Alcance: `requirements.md`, `design.md` y `.kiro/steering/*.md` del workspace `/tmp/sfgf-auditoria-spec/FEAT-001-7c52f88`. No se modificó ningún archivo de la spec.

## Tabla de precedencia (todas las operaciones: `GET /`, `POST /api/calculos-iva` y cualquier otra)

| Orden | Regla | Código | Cláusula |
| :---: | --- | :---: | --- |
| 1 | Falla no controlada antes de decidir el tamaño del cuerpo | `500` | REQ-03.4 |
| 2 | Cuerpo de más de 1024 bytes | `413` | REQ-01.6 |
| 3 | Falla no controlada después de decidir cuerpo ≤ 1024 y antes de enviar | `500` | REQ-03.2 |
| 4 | Path que no es Ruta exacta | `404` | REQ-03.1 |
| 5 | Método no permitido en Ruta exacta (incluido `OPTIONS`) | `405` | REQ-01.8, REQ-01.9 |
| 6 | Solicitud de cálculo inválida (solo `POST /api/calculos-iva`) | `422` | REQ-01.7 |
| 7 | Solicitud válida / `GET /` | `200` | REQ-01.1 a REQ-01.5 / REQ-02.1 |
| — | Autenticación, autorización | n/a | Fuera de alcance |
| — | Existencia de recurso, estado, conflicto de versión | n/a | Excluidos (sin persistencia ni estados) |

El orden queda determinado por la definición «Precedencia de solicitud». Los problemas son que varias cláusulas lo contradicen leídas solas (hallazgos 1 y 2) y algunos casos de borde (hallazgos 26 y 35).

Preguntas transversales cerradas correctamente por exclusión o definición, sin hallazgo: acceso por objeto (no hay recursos ni propietarios), idempotencia (operación sin estado, excluida en «Fuera de alcance»), concurrencia y fallas de persistencia en servidor (sin persistencia; «límites de concurrencia» excluidos), «ahora» e instantes (excluidos), tamaño máximo del cuerpo (1024 bytes), formato único de error incluido el `500`, y no reflejo de entradas en errores.

## Hallazgos

1. **severidad**: `HIGH`
   **cláusula o propiedad afectada**: `REQ-01.6` frente a `REQ-03.4`
   **qué dice el texto**: `REQ-01.6` dice «IF cualquier solicitud … tiene un cuerpo de más de 1024 bytes, THEN … `413`». `REQ-03.4` dice que una falla no controlada antes de decidir el tamaño responde `500`. Con cuerpo > 1024 y esa falla, las dos cláusulas se disparan y dan códigos distintos. El ganador (`500`) solo aparece en la definición «Precedencia de solicitud», que `REQ-01.6` no cita. No lo califico `CRITICAL` porque el documento sí fija el ganador; el defecto es que la cláusula firmable, leída sola, lo contradice.
   **cómo corregirlo**: condicionar `REQ-01.6`: «IF no ocurrió una falla no controlada antes de decidir el tamaño del cuerpo AND la solicitud tiene un cuerpo de más de 1024 bytes, THEN …», o citar la definición de precedencia dentro de la cláusula.

2. **severidad**: `HIGH`
   **cláusula o propiedad afectada**: `REQ-03.2` frente a `REQ-01.1` a `REQ-01.5`, `REQ-01.7`, `REQ-01.8`, `REQ-02.1` y `REQ-03.1`
   **qué dice el texto**: `REQ-03.2` exige `500` ante una falla no controlada posterior a la decisión de tamaño y anterior al envío. Las cláusulas de `200`, `404`, `405` y `422` tienen disparadores incondicionales («WHEN … recibe una Solicitud de cálculo válida», «IF … usa un path que no es una Ruta exacta») que se solapan con ese caso y piden otro código. La regla «el `500` prevalece sobre cualquier resultado pendiente» vive solo en el glosario y en CLR-03.
   **cómo corregirlo**: agregar a cada una de esas cláusulas la condición «y no ocurre una falla no controlada antes del envío», o convertir la precedencia en una cláusula EARS explícita (por ejemplo `REQ-03.5`: «IF ocurre una falla no controlada … THEN … `500` en lugar de cualquier respuesta definida por REQ-01.1 a REQ-01.5, REQ-01.7, REQ-01.8, REQ-02.1 y REQ-03.1»).

3. **severidad**: `HIGH`
   **cláusula o propiedad afectada**: `REQ-02.2` (y «Page contract» de `design.md`)
   **qué dice el texto**: «SHALL enviar a la API de cálculo una solicitud con un objeto JSON». No fija el encabezado `Content-Type`. `fetch` con un cuerpo string envía por defecto `text/plain;charset=UTF-8`, y la Solicitud de cálculo válida exige exactamente un `Content-Type: application/json`. Una Página que cumpla REQ-02.2 a REQ-02.4 al pie de la letra recibiría `422` en todas las consultas.
   **cómo corregirlo**: agregar una cláusula: «WHEN un Visitante activa el control de consulta, THE Sistema SHALL enviar la solicitud con método `POST` a `/api/calculos-iva`, sin query y con exactamente un encabezado `Content-Type: application/json`», y una aserción de inspección trazable a esa cláusula.

4. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: Glosario, «Solicitud de cálculo válida» / «Solicitud de cálculo inválida»
   **qué dice el texto**: la válida pide un `Content-Type` «con el valor `application/json`»; la inválida habla de «un media type ausente o distinto de `application/json`». No queda claro si `application/json; charset=utf-8`, `Application/JSON` (los media types no distinguen mayúsculas según RFC 9110) o espacios alrededor del valor son válidos.
   **cómo corregirlo**: definir si se compara el valor completo byte a byte o el media type sin parámetros y sin distinguir mayúsculas, y listar el caso `; charset=utf-8` como válido o inválido.

5. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: Glosario, «Solicitud de cálculo válida»
   **qué dice el texto**: «contiene un objeto JSON» sin codificación. `json.loads` de Python sobre bytes detecta y acepta UTF-16 y UTF-32; tampoco se dice qué pasa con un BOM UTF-8.
   **cómo corregirlo**: fijar «el cuerpo es UTF-8 sin BOM (RFC 8259 §8.1); cualquier otra codificación o un BOM vuelven inválida la solicitud» y agregarlo a las categorías de `422`.

6. **severidad**: `LOW`
   **cláusula o propiedad afectada**: Glosario, «Solicitud de cálculo válida»
   **qué dice el texto**: «El valor de `neto` es un string ASCII …» y «caracteres fuera de ASCII». No aclara si el valor se evalúa antes o después de decodificar escapes JSON: `"\u0031\u0030\u0030"` decodifica a `"100"`, y `"\u006eeto"` a la clave `neto`.
   **cómo corregirlo**: declarar que la validación se aplica al valor decodificado (y entonces esos casos son válidos), o que los escapes `\u` en claves o valores vuelven inválida la solicitud.

7. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: Glosario, «Solicitud de cálculo inválida» («cualquier parámetro de query, vacío o repetido»)
   **qué dice el texto**: no aclara si `POST /api/calculos-iva?` (un `?` sin parámetros) contiene query. En ASGI, `query_string` es `b""` tanto para `/x` como para `/x?`, así que la diferencia no es observable por la aplicación y el resultado esperado no se puede probar.
   **cómo corregirlo**: definir «contiene query» como «`query_string` no vacío», o declarar el `?` vacío como equivalente a sin query.

8. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: Glosario, «Ruta exacta»
   **qué dice el texto**: «un path que coincide byte a byte con `/` o `/api/calculos-iva`». No dice si se compara el path crudo (`raw_path`) o el decodificado. `/%61pi/calculos-iva` coincide en forma decodificada y no coincide en forma cruda, así que puede dar `200`/`422` o `404`.
   **cómo corregirlo**: fijar la representación («el request-target crudo, sin decodificar porcentajes») y agregar un caso con percent-encoding a las pruebas de `404`.

9. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: `REQ-01.6`, Glosario «Precedencia de solicitud» y «Decisiones clave» de `design.md`
   **qué dice el texto**: «cuerpo de más de 1024 bytes» no define cómo se mide. El diseño rechaza por `Content-Length` declarado sin leer el cuerpo, y cuenta bytes si el encabezado «falta o no es fiable», un término que no está definido. Quedan sin respuesta un `Content-Length` > 1024 con cuerpo real menor, un `Content-Length` inválido o repetido, y un `Content-Length` junto con `Transfer-Encoding`.
   **cómo corregirlo**: definir «tamaño del cuerpo» (bytes recibidos tras decodificar el framing, o `Content-Length` declarado si es mayor) y qué responde un `Content-Length` inválido o repetido; eliminar «no es fiable» del diseño.

10. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Glosario, «Identificador de correlación» (`REQ-03.3`)
    **qué dice el texto**: «UUID opaco nuevo». No fija versión ni forma canónica (minúsculas, guiones, 36 caracteres, sin llaves ni prefijo `urn:uuid:`), así que una prueba no puede validar el formato.
    **cómo corregirlo**: «UUID versión 4 en forma canónica RFC 9562 de 36 caracteres en minúsculas», con una aserción de formato en los tests de correlación.

11. **severidad**: `LOW`
    **cláusula o propiedad afectada**: Glosario, «Problema sanitizado»
    **qué dice el texto**: enumera los valores de `status` (`413`, `422`, …) sin decir el tipo JSON. El miembro podría ser número o string.
    **cómo corregirlo**: «`status` es un entero JSON igual al código HTTP; `type`, `title`, `code` y `correlation_id` son strings».

12. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.3` y Glosario «Resultado de cálculo»
    **qué dice el texto**: «responder `200` con un Resultado de cálculo». El media type de la respuesta exitosa (`application/json`) solo está en `design.md`. Los requisitos sí lo fijan para el HTML (`REQ-02.1`) y para los errores.
    **cómo corregirlo**: incluir «con `Content-Type: application/json`» en `REQ-01.3` o en la definición de Resultado de cálculo.

13. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-01.8`
    **qué dice el texto**: responde `405` con el Problema sanitizado sin decir si se incluye el encabezado `Allow`, que RFC 9110 §15.5.6 exige en un `405` y que Starlette emite por defecto.
    **cómo corregirlo**: declarar «incluye `Allow: GET` en `/` y `Allow: POST` en `/api/calculos-iva`», o excluirlo explícitamente.

14. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.9` (atomicidad)
    **qué dice el texto**: «SHALL responder sin encabezados CORS y tratar `OPTIONS` según `REQ-01.8`». Son dos resultados en una cláusula.
    **cómo corregirlo**: dividirla en dos: una para la ausencia de encabezados CORS y otra para `OPTIONS` → `405`.

15. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.9` (patrón EARS)
    **qué dice el texto**: usa `WHERE` («WHERE una solicitud contiene un encabezado `Origin`»). En EARS, `WHERE` sirve para características opcionales del producto, no para un evento de la solicitud.
    **cómo corregirlo**: reescribirla como evento: «WHEN el Sistema recibe una solicitud con encabezado `Origin`, THE Sistema SHALL …», o como ubicua: «THE Sistema SHALL no emitir …».

16. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-01.9`, Glosario «CORS desactivado» y `design.md` («Access-Control-Allow-*», «cualquier encabezado CORS»)
    **qué dice el texto**: el glosario enumera cuatro encabezados. El diseño habla de `Access-Control-Allow-*` y de «cualquier encabezado CORS». `Access-Control-Expose-Headers` y `Access-Control-Max-Age` quedan fuera de la lista de los requisitos.
    **cómo corregirlo**: definir «encabezado CORS» como «todo encabezado de respuesta cuyo nombre empiece con `Access-Control-`» en ambos documentos.

17. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-02.1`
    **qué dice el texto**: «WHEN `GET /` recibe un cuerpo de como máximo 1024 bytes». El disparador habla de recibir un cuerpo, y un `GET` normalmente no trae ninguno.
    **cómo corregirlo**: «WHEN el Sistema recibe `GET /` sin cuerpo o con un cuerpo de como máximo 1024 bytes, …».

18. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Glosario «Página de cálculo» (`REQ-02.1`, `REQ-02.4`)
    **qué dice el texto**: «un selector de Tasa». Las opciones exactas (`21`, `10.5`, `27`, con esos `value`) solo están en el «Page contract» de `design.md`. Un selector con `value="10,5"` cumple los requisitos y produce siempre `422`.
    **cómo corregirlo**: fijar en el glosario o en una cláusula que el selector tiene exactamente tres opciones con `value` `21`, `10.5` y `27`.

19. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.5` / `REQ-02.6` (falta una cláusula)
    **qué dice el texto**: ante un `200`, se escriben `#iva` y `#total`, pero ninguna cláusula dice qué pasa con `#error-calculo`. Después de un error y luego un éxito, la Página mostraría el resultado junto a «No se pudo calcular el IVA.».
    **cómo corregirlo**: agregar «WHEN la Página recibe un Resultado de cálculo con estado `200`, THE Sistema SHALL asignar el string vacío a `#error-calculo.textContent`».

20. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.5` a `REQ-02.8` (falta una cláusula)
    **qué dice el texto**: los éxitos exigen «un Resultado de cálculo con estado `200`». Los errores cubren «estado distinto de `200`» o «Falla de red», y la Falla de red se define como algo anterior a recibir respuesta HTTP. Un `200` con cuerpo no JSON o sin `iva`/`total` (por ejemplo, de un proxy) no cae en ninguna cláusula.
    **cómo corregirlo**: ampliar la condición de error: «IF … recibe un estado distinto de `200`, un cuerpo que no es un Resultado de cálculo, o detecta una Falla de red, THEN …».

21. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.2` a `REQ-02.8` (concurrencia en la Página)
    **qué dice el texto**: «Cada activación … envía». Nada dice qué pasa con activaciones repetidas antes de recibir respuesta. Si las respuestas llegan en otro orden, la Página puede mostrar el IVA y el Total de un Neto anterior al que está en el campo, lo que choca con el objetivo de negocio.
    **cómo corregirlo**: agregar una cláusula, por ejemplo «solo la respuesta de la activación más reciente actualiza `#iva`, `#total` y `#error-calculo`», o excluirlo explícitamente en «Fuera de alcance».

22. **severidad**: `LOW`
    **cláusula o propiedad afectada**: Glosario «Falla de red» (`REQ-02.7`, `REQ-02.8`)
    **qué dice el texto**: «rechazo de la operación de red … antes de recibir una respuesta HTTP». Una solicitud que nunca se resuelve no es un rechazo, así que la Página queda sin resultado ni mensaje de error indefinidamente.
    **cómo corregirlo**: fijar un tiempo máximo de espera (por ejemplo, 10 s con `AbortController`) que cuente como Falla de red, o excluir el caso explícitamente.

23. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.7` (atomicidad)
    **qué dice el texto**: dos condiciones («estado distinto de `200` o … Falla de red») y dos resultados («vaciar `#iva.textContent` y `#total.textContent`»).
    **cómo corregirlo**: dividirla en cláusulas de una condición y un resultado (estado ≠ 200 → `#iva` vacío; estado ≠ 200 → `#total` vacío; Falla de red → ídem), o definir un término «Respuesta fallida» y usarlo como condición única.

24. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.8` (atomicidad)
    **qué dice el texto**: dos condiciones («estado distinto de `200` o … Falla de red») para un mismo resultado.
    **cómo corregirlo**: dividirla en dos cláusulas o usar el término único «Respuesta fallida» propuesto en el hallazgo 23.

25. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.4`
    **qué dice el texto**: «IF ocurre una falla no controlada antes de que el Sistema … decida el tamaño del cuerpo y el Sistema … puede formar una respuesta». Tiene dos condiciones, y la segunda («puede formar una respuesta») no es observable ni está definida, así que una prueba no puede establecerla.
    **cómo corregirlo**: eliminar la segunda condición de la cláusula y tratar aparte el caso en que no hay respuesta posible (hallazgo 26). Definir «falla no controlada» (por ejemplo, «toda excepción no mapeada a `404`, `405`, `413` o `422`»).

26. **severidad**: `LOW`
    **cláusula o propiedad afectada**: Glosario «Precedencia de solicitud» y `REQ-03.4`
    **qué dice el texto**: «Una vez decidido ese `413`, ninguna falla posterior lo reemplaza», y el `500` aplica solo si «el Sistema puede formar una respuesta». No se dice qué ocurre si falla la construcción del propio `413` o si no se puede formar ninguna respuesta (cierre de conexión, respuesta del servidor ASGI, etc.).
    **cómo corregirlo**: declarar la conducta (por ejemplo, «se cierra la conexión sin respuesta») o excluir esos casos explícitamente.

27. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Glosario «Precedencia de solicitud» / CLR-03 («El `413` ya decidido no se reemplaza»)
    **qué dice el texto**: la regla no está en ninguna cláusula EARS y la «Testing Strategy» no declara la prueba: solo lista «fallo forzado antes y después de decidir el tamaño del cuerpo para `500`», no «fallo forzado después de decidir `413` → sigue `413`».
    **cómo corregirlo**: agregar la cláusula («IF ocurre una falla no controlada después de decidir un `413`, THEN THE Sistema SHALL responder igualmente `413` …») y su prueba de integración.

28. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `design.md`, «Request lifecycle and precedence», paso 2
    **qué dice el texto**: «el handler final devuelve `500` … con el identificador de correlación disponible». Sugiere que el identificador puede no estar disponible (por ejemplo, si la falla ocurre al generarlo). En ese caso el Problema sanitizado incumpliría sus cinco miembros exactos y `REQ-03.3`.
    **cómo corregirlo**: garantizar en el diseño que el handler final genera un UUID nuevo si no existe uno, y probar una falla en el propio middleware de contexto.

29. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Checklist transversal (configuración y secretos), sin cláusula ni exclusión
    **qué dice el texto**: no hay fila sobre variables de entorno. `tech.md` declara `DI_JWT_SECRET` obligatoria y `DI_DATABASE_URL` opcional, y `structure.md` arranca con `Settings.desde_entorno()`. La Feature excluye JWT y base de datos, pero no dice si la app sigue exigiendo esas variables para arrancar ni qué pasa con un valor inválido.
    **cómo corregirlo**: agregar el cierre: qué variables lee la app en esta Feature, cuáles son obligatorias y qué ocurre al arrancar sin ellas o con un valor inválido (sin mostrar el valor en el error).

30. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Checklist transversal «¿Qué datos se registran en logs?»
    **qué dice el texto**: «la Feature no registra cuerpos de solicitud, encabezados, tokens ni datos personales». No menciona path ni query. El access log de uvicorn registra el path con su query por defecto, y `security-policies.md` §3.4 marca justamente la telemetría nativa como defecto recurrente.
    **cómo corregirlo**: declarar si se registran path y query, y en caso negativo exigir el access log nativo desactivado o redactado.

31. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Checklist transversal «¿Qué datos se registran en logs?» (verificación)
    **qué dice el texto**: es una definición sin cláusula EARS, y la «Testing Strategy» no declara ninguna prueba que la verifique (por ejemplo, con `caplog` y marcadores).
    **cómo corregirlo**: convertirla en cláusula y declarar una prueba que envíe marcadores en cuerpo, encabezados y query y verifique que no aparecen en los registros.

32. **severidad**: `LOW`
    **cláusula o propiedad afectada**: Checklist transversal «¿Qué revelan los encabezados de respuesta?» / `design.md` («eliminan versiones de framework y servidor»)
    **qué dice el texto**: prohíbe versiones, pero no aclara si `Server: uvicorn` (nombre sin versión, emitido por defecto) es aceptable.
    **cómo corregirlo**: «la respuesta no incluye `Server` ni `X-Powered-By`», o «puede incluir `Server` sin versión».

33. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Checklist transversal «¿Qué revelan los encabezados de respuesta?» (verificación)
    **qué dice el texto**: es una definición sin cláusula EARS ni prueba declarada en la «Testing Strategy».
    **cómo corregirlo**: convertirla en cláusula y agregar una prueba de integración que revise los encabezados de `200`, `404`, `405`, `413`, `422` y `500`.

34. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `design.md`, «Error Handling», párrafo de logs
    **qué dice el texto**: «Los logs usan `logging` con `correlation_id`, sin cuerpos …, mensajes de parseo ni detalles de excepciones en las respuestas». No se entiende si los detalles de excepción quedan fuera de los logs o fuera de las respuestas, ni si un `500` se registra en el log.
    **cómo corregirlo**: separar las dos reglas: qué se registra ante un `500` (por ejemplo, tipo de excepción y `correlation_id`, sin mensaje) y qué nunca se devuelve al cliente.

35. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Checklist transversal «¿Hay formato de error único?»
    **qué dice el texto**: el formato único cubre `404`, `405`, `413`, `422` y `500`. Los errores que genera el servidor ASGI antes de la aplicación (HTTP malformado → `400`, encabezados demasiado grandes → `431`, `Content-Length` inválido) salen en texto plano y sin `X-Correlation-ID`, contra `REQ-03.3` («cada respuesta»). No hay cláusula ni exclusión para ellos.
    **cómo corregirlo**: excluirlos explícitamente en «Fuera de alcance» («respuestas generadas por el servidor HTTP antes de la aplicación») o definir su formato y un tope de tamaño de encabezados.

36. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.2` a `REQ-02.8` / «Testing Strategy» (inspección estática)
    **qué dice el texto**: las cláusulas describen conducta en tiempo de ejecución («cada activación», «recibe … estado»). La evidencia automatizada es una «inspección estática trazable» que «no ejecuta JavaScript», sin criterio de aprobación definido (qué patrón textual prueba cada cláusula y cuál la refuta).
    **cómo corregirlo**: definir para cada cláusula la aserción estática concreta (por ejemplo, «el handler contiene `JSON.stringify({neto: input.value, tasa: select.value})` y no contiene `trim`, `parseFloat`, `Number(` ni `replace(`»), o aceptar explícitamente la verificación manual de demo como evidencia de aprobación de esas cláusulas.

37. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `PROP-01` (estrategia más estrecha que las cláusulas que valida)
    **qué dice el texto**: verifica «el cálculo de dominio» con Netos «representados por enteros de 1 a 100000000 centavos». `REQ-01.1` y `REQ-01.2` restringen los miembros `iva` y `total` del Resultado de cálculo (strings de la respuesta) para toda Solicitud válida, que admite `neto` con cero, uno o dos decimales (`"100"`, `"100.0"`, `"100.00"`). La estrategia genera una única representación por valor y no ejercita la conversión string → `Decimal` ni el formateo del DTO.
    **cómo corregirlo**: generar el `neto` como string en sus tres formas (sin decimales, uno y dos), pasarlo por `calcular` (o por la API) y comparar los strings `iva` y `total` del DTO con el oráculo de centavos formateado con dos decimales.

38. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.7` / Glosario «Solicitud de cálculo válida» (sin propiedad)
    **qué dice el texto**: la frontera válida/inválida de `neto` (expresión regular y rango) solo se prueba con «categorías de `422`» de ejemplo. `testing-tdd.md` §2 pide generadores del espacio válido e inválido, y `security-policies.md` §3.1 marca como defecto recurrente el salto de línea final (`"100\n"`) aceptado por `re.match` con `$`. Ninguno de los dos está en la «Testing Strategy».
    **cómo corregirlo**: agregar una propiedad `PROP-02`: para todo string, la API responde `200` si y solo si coincide por completo con la expresión y está en rango, y `422` en otro caso, con un oráculo propio en el test. Fijar `"100\n"`, `"100 "` y `"0"` como `@example`.

39. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `design.md`, «Decisiones clave» (validación con Pydantic)
    **qué dice el texto**: «Pydantic v2 con `strict=True` y `extra="forbid"» sin decir cómo se exige la coincidencia completa. La restricción `pattern` de Pydantic v2 tiene semántica de búsqueda (no anclada), y `security-policies.md` §3.1 exige `re.fullmatch` o `\A…\Z`.
    **cómo corregirlo**: declarar en el diseño que el patrón se valida con `re.fullmatch` (o anclado con `\A…\Z`) sobre el string recibido.

40. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `design.md`, diagrama de secuencia de «Architecture»
    **qué dice el texto**: el diagrama muestra `413`, `404`, `405`, `422` y `200`, pero no los dos caminos de `500` que el texto de precedencia pone en primer y tercer lugar.
    **cómo corregirlo**: agregar al diagrama las ramas «falla antes de decidir tamaño → `500`» y «falla posterior → `500`».

**Totales**: CRITICAL 0 · HIGH 3 · MEDIUM 26 · LOW 11
