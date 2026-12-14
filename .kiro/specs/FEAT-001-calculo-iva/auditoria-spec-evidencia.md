# Auditoría independiente de especificación — `FEAT-001` Cálculo de IVA

- **Documentos auditados**: `requirements.md` v1.4.0 y `design.md` (trazado a v1.4.0).
- **Políticas de referencia**: `.kiro/steering/product.md` (incluida §6 «Decisiones de la demo»), `security-policies.md`, `tech.md`, `structure.md`, `testing-tdd.md`, `progress-protocol.md` y `checklist-transversal.md`.
- **Alcance**: solo la especificación. Que todavía no haya código ni tests no se reporta como hallazgo. No se modificó ningún archivo de la spec.
- **Recorrido**: glosario, `REQ-01.1` a `REQ-01.9`, `REQ-02.1` a `REQ-02.9`, `REQ-03.1` a `REQ-03.5`, `PROP-01` y después las preguntas transversales. Los hallazgos del glosario se asignan a la primera cláusula donde cambian el resultado observable.

## Tabla de precedencia reconstruida

Hay una sola operación con escritura de respuesta: toda solicitud HTTP. Autenticación, autorización, existencia de recurso, estado, conflicto e idempotencia están excluidos (fuera de alcance y `product.md` §6).

| Orden | Regla | Código | Cláusula |
| :---: | --- | :---: | --- |
| 0 | Falla no controlada antes de decidir el tamaño del cuerpo, si se puede formar una respuesta | `500` | `REQ-03.4` |
| 1 | Cuerpo de más de 1024 bytes, en cualquier ruta y método | `413` | `REQ-01.6` |
| 1b | Falla no controlada después de decidir `413` | `413` (se mantiene) | `REQ-03.5` |
| 2 | Falla no controlada después de decidir que el cuerpo entra en el límite, antes de enviar la respuesta | `500` (reemplaza lo pendiente) | `REQ-03.2` |
| 3 | El path no es una Ruta exacta | `404` | `REQ-03.1` |
| 4 | Método no permitido sobre una Ruta exacta (incluido `OPTIONS`) | `405` | `REQ-01.8`, `REQ-01.9` |
| 5 | `POST /api/calculos-iva` con una Solicitud de cálculo inválida | `422` | `REQ-01.7` |
| 6 | `POST /api/calculos-iva` válida / `GET /` | `200` | `REQ-01.1` a `REQ-01.5` / `REQ-02.1` |

Las guardas de las cláusulas hacen que los órdenes 0 a 6 no se solapen en el texto. Los huecos que quedan vienen de términos sin definir («falla no controlada», cómo se mide el cuerpo, una query vacía) y de casos sin cubrir (no poder formar una respuesta, errores que genera el servidor ASGI). Están en los hallazgos 6, 7, 9, 20, 26 y 28.

## Hallazgos

### `REQ-01.3` (y la definición de Solicitud de cálculo válida/inválida)

1. **severidad**: `MEDIUM`
   - **cláusula o propiedad afectada**: `REQ-01.3`
   - **qué dice el texto**: «SHALL responder `200` con un Resultado de cálculo». El Resultado de cálculo se define solo como un objeto JSON. El media type de la respuesta `200` aparece únicamente en `design.md` («`Content-Type: application/json`»), pero `REQ-02.1` sí fija el `Content-Type` de la página y el glosario fija `application/problem+json` para los errores.
   - **cómo corregirlo**: agregar a `REQ-01.3` o a la definición de Resultado de cálculo «con `Content-Type: application/json`» (indicando si lleva `charset` o no), para que el contrato de éxito se pueda verificar igual que el de error.

2. **severidad**: `MEDIUM`
   - **cláusula o propiedad afectada**: `REQ-01.3` / `REQ-01.7` (glosario: Solicitud de cálculo válida e inválida)
   - **qué dice el texto**: la válida exige «exactamente un encabezado `Content-Type` con el **valor** `application/json`». La inválida enumera «un **media type** ausente o distinto de `application/json`». Con `application/json; charset=utf-8` o `Application/JSON`, el media type es `application/json`, así que no cae en ese ítem de la lista de inválidas, pero el valor tampoco es exactamente `application/json`. Un implementador puede responder `200` y otro `422`.
   - **cómo corregirlo**: usar un solo criterio en las dos definiciones. Por ejemplo: «el valor del encabezado, comparado byte a byte, es `application/json`; cualquier parámetro (`charset`) o diferencia de mayúsculas lo vuelve inválido». La otra opción es admitir explícitamente `charset=utf-8` y comparar el tipo sin distinguir mayúsculas.

3. **severidad**: `MEDIUM`
   - **cláusula o propiedad afectada**: `REQ-01.3` / `REQ-01.7` (glosario: «no contiene query», «cualquier parámetro de query, vacío o repetido»)
   - **qué dice el texto**: no define si `POST /api/calculos-iva?` (un `?` sin nada después) «contiene query». ASGI entrega `query_string = b""` tanto para `?` como para la ausencia de query, así que la implementación natural responde `200`. Una lectura literal de «query vacía» espera `422`.
   - **cómo corregirlo**: definir la query como «`query_string` no vacío tal como lo entrega el servidor» y declarar que un `?` final sin contenido equivale a no tener query (o definir el caso contrario y exigir `raw_path`/`raw query` para detectarlo).

4. **severidad**: `LOW`
   - **cláusula o propiedad afectada**: `REQ-01.3` / `REQ-01.7` (glosario: «string ASCII… no se normaliza el valor antes de validarlo»)
   - **qué dice el texto**: no aclara si el formato y el alfabeto ASCII se evalúan sobre el valor JSON decodificado o sobre los bytes crudos. `{"neto":"\u0031\u0030\u0030","tasa":"21"}` decodifica a `"100"` (respuesta `200`), pero una lectura de «sin normalizar» puede considerar el escape como no ASCII o no coincidente (respuesta `422`).
   - **cómo corregirlo**: declarar que la regex y la restricción ASCII se aplican al string ya decodificado por el parser JSON (o prohibir escapes `\u` en esos valores).

### `REQ-01.6`

5. **severidad**: `MEDIUM`
   - **cláusula o propiedad afectada**: `REQ-01.6`
   - **qué dice el texto**: «un cuerpo de más de 1024 bytes». No define qué se mide: el `Content-Length` declarado o los bytes efectivamente leídos; bytes en el cable o después de un `Content-Encoding` (`gzip`); `Transfer-Encoding: chunked`. El diseño agrega un criterio que el requisito no tiene: «Si el encabezado `Content-Length` supera el límite, rechaza sin leer el cuerpo; si falta o no es fiable…». «No es fiable» no está definido.
   - **cómo corregirlo**: definir en el glosario «tamaño del cuerpo = bytes del cuerpo del mensaje tal como llegan, sin decodificar `Content-Encoding`; con `Content-Length` > 1024 se decide `413` sin leer; sin `Content-Length` se cuentan los bytes recibidos». Declarar además qué pasa con un `Content-Encoding` distinto de `identity` (fuera de alcance o `422`).

### `REQ-01.7`

6. **severidad**: `LOW`
   - **cláusula o propiedad afectada**: `REQ-01.7` (glosario: Solicitud de cálculo inválida)
   - **qué dice el texto**: «una solicitud `POST`… **de tamaño** no superior a 1024 bytes». La definición de válida y las demás cláusulas hablan del tamaño **del cuerpo**. «Tamaño» de la solicitud puede leerse como encabezados más cuerpo.
   - **cómo corregirlo**: reemplazar por «cuyo cuerpo no supera 1024 bytes».

### `REQ-01.8`

7. **severidad**: `LOW`
   - **cláusula o propiedad afectada**: `REQ-01.8`
   - **qué dice el texto**: «usa un método distinto **del permitido** sobre una Ruta exacta». La cláusula no dice cuál es el método permitido en cada ruta. Solo se infiere del glosario (`GET /`, `POST /api/calculos-iva`) y lo explicita el diseño. Tampoco dice nada de `HEAD /`: Starlette lo agrega automáticamente a las rutas `GET`, y HTTP espera que `HEAD` acompañe a `GET`.
   - **cómo corregirlo**: enunciar en la cláusula «método distinto de `GET` en `/` o distinto de `POST` en `/api/calculos-iva`, incluidos `HEAD` y `OPTIONS`», o decidir de forma explícita que `HEAD /` se admite.

8. **severidad**: `LOW`
   - **cláusula o propiedad afectada**: `REQ-01.8`
   - **qué dice el texto**: el `405` se define solo por su Problema sanitizado. No se dice si lleva el encabezado `Allow`, que RFC 9110 §15.5.6 exige en un `405`. Los tests del diseño buscan marcadores «en cuerpo ni encabezados», sin regla para `Allow`.
   - **cómo corregirlo**: declarar si el `405` incluye `Allow: GET` / `Allow: POST` según la ruta (no refleja datos de la solicitud) o excluirlo de forma explícita.

### `REQ-01.9`

9. **severidad**: `MEDIUM`
   - **cláusula o propiedad afectada**: `REQ-01.9`
   - **qué dice el texto**: «SHALL responder sin encabezados CORS **y** tratar `OPTIONS` según `REQ-01.8`». Son dos resultados en una cláusula, y el segundo es una referencia cruzada, no un resultado observable. Además repite lo que `REQ-01.8` ya cubre, porque `OPTIONS` es un método distinto del permitido.
   - **cómo corregirlo**: dejar `REQ-01.9` solo con la ausencia de encabezados CORS. Si hace falta, agregar a `REQ-01.8` el ejemplo explícito de `OPTIONS` (con o sin `Origin`).

10. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-01.9`
    - **qué dice el texto**: «WHERE una solicitud contiene un encabezado `Origin`…». En EARS, `WHERE` se reserva para características opcionales del producto. Una condición de la solicitud usa `WHEN` o `IF`. Además la cláusula solo cubre las solicitudes con `Origin`, aunque el glosario («CORS desactivado») dice que el sistema nunca emite esos encabezados.
    - **cómo corregirlo**: reescribirla como requisito ubicuo: «THE Sistema de cálculo de IVA SHALL omitir los encabezados `Access-Control-*` en toda respuesta», o como `WHEN una solicitud contiene Origin, THE … SHALL …`.

11. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-01.9` (glosario: CORS desactivado)
    - **qué dice el texto**: la lista cerrada de encabezados prohibidos contiene `Access-Control-Allow-Origin`, `-Methods`, `-Headers` y `-Credentials`. Quedan fuera `Access-Control-Expose-Headers` y `Access-Control-Max-Age`. El diseño habla de «cualquier encabezado CORS».
    - **cómo corregirlo**: definir «encabezados CORS» como «todo encabezado cuyo nombre empieza con `Access-Control-`».

### `REQ-02.1` (y la definición de Página de cálculo)

12. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.1` (glosario: Página de cálculo)
    - **qué dice el texto**: «un selector de Tasa». El requisito no fija qué opciones tiene el selector, sus `value` ni cuál está seleccionada al inicio. Solo el diseño dice «un `select` con exactamente `21`, `10.5` y `27`». Como `REQ-02.4` envía `select.value` literalmente, las opciones definen qué Tasas puede enviar la página, y el cliente firma sin verlas.
    - **cómo corregirlo**: agregar al glosario o a una cláusula: «el selector tiene exactamente tres opciones con `value` `21`, `10.5` y `27`, en ese orden, y `21` seleccionada al cargar» (o la elección que corresponda).

13. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-02.1` / `REQ-02.3` (glosario: Página de cálculo)
    - **qué dice el texto**: «un campo de Neto». No dice de qué tipo es. Con `<input type="number">`, `input.value` ya está normalizado por el navegador (por ejemplo, `"1,5"` da `""`), y entonces «el valor exacto de `input.value`» de `REQ-02.3` deja de ser lo que escribió el Visitante. Solo el diseño dice «`input` de texto».
    - **cómo corregirlo**: fijar en el requisito `<input type="text">` para el Neto.

14. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-02.1`
    - **qué dice el texto**: «WHEN `GET /` **recibe un cuerpo** de como máximo 1024 bytes…». Leída literalmente, la cláusula no cubre el caso principal: un `GET /` sin cuerpo.
    - **cómo corregirlo**: «WHEN `GET /` recibe una solicitud cuyo cuerpo, si existe, no supera 1024 bytes…».

15. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-02.1`
    - **qué dice el texto**: la decisión de `product.md` §6 «sin recursos externos» (y sin framework ni build) no aparece en ninguna cláusula. Solo está en el diseño y en la inspección estática. Es un control de seguridad (no cargar scripts de terceros) que el cliente no firma.
    - **cómo corregirlo**: agregar una cláusula: «la Página de cálculo SHALL no referenciar recursos de otro origen (`src`/`href` absolutos, `@import`, `fetch` a otro host)».

### `REQ-02.2`

16. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-02.2`
    - **qué dice el texto**: «WHEN un Visitante **activa el control de consulta**». No define qué es «activar»: clic, `Enter` en el campo de Neto o envío de un `<form>`. Si el control está en un formulario y no se cancela el envío nativo, el navegador además navega a `GET /?…`, y eso rompe «exactamente una solicitud `POST`».
    - **cómo corregirlo**: definir la activación (por ejemplo, «clic en el botón o `Enter` en el campo de Neto») y exigir que ninguna activación provoque navegación.

17. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-02.2`
    - **qué dice el texto**: una sola cláusula fija cinco resultados: cantidad de solicitudes, método, path, ausencia de query, un único `Content-Type` exacto y cuerpo objeto JSON.
    - **cómo corregirlo**: separarla en cláusulas atómicas, por ejemplo una para «exactamente una solicitud por activación», otra para método y path, y otra para el encabezado. Así cada una se traza a una aserción.

### `REQ-02.5`, `REQ-02.6` y `REQ-02.9` frente a `REQ-02.7` y `REQ-02.8`

18. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.5`, `REQ-02.6`, `REQ-02.9` / `REQ-02.7`, `REQ-02.8`
    - **qué dice el texto**: las cláusulas de éxito se disparan con «un **Resultado de cálculo** con estado `200`». Las de error se disparan con «estado distinto de `200`» o con una «Falla de red», definida como «antes de recibir una respuesta HTTP». Ninguna cubre un `200` cuyo cuerpo no es un Resultado de cálculo (JSON inválido, miembros faltantes, un proxy que devuelve HTML) ni una falla al leer el cuerpo después de recibir el estado `200`. Para ese caso no se sabe qué muestran `#iva`, `#total` y `#error-calculo`.
    - **cómo corregirlo**: agregar una cláusula `IF la Página recibe un 200 cuyo cuerpo no es un Resultado de cálculo o no puede leerse, THEN …` con el mismo tratamiento que `REQ-02.7`/`REQ-02.8`, o ampliar la definición de Falla de red.

### `REQ-02.7`

19. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.7`
    - **qué dice el texto**: «IF … recibe un estado distinto de `200` **o** detecta una Falla de red, THEN … SHALL vaciar `#iva.textContent` **y** `#total.textContent`». Tiene dos condiciones y dos resultados.
    - **cómo corregirlo**: separarla en cláusulas atómicas (estado distinto de `200` / Falla de red) × (`#iva` / `#total`), o al menos una cláusula por condición.

### `REQ-02.8`

20. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.8`
    - **qué dice el texto**: «IF … recibe un estado distinto de `200` **o** detecta una Falla de red, THEN … SHALL asignar exactamente `No se pudo calcular el IVA.`». Tiene dos condiciones distintas, que se prueban por caminos distintos (respuesta HTTP frente a rechazo de `fetch`).
    - **cómo corregirlo**: una cláusula para el estado distinto de `200` y otra para la Falla de red.

### Página de cálculo (transversal a `REQ-02.x`)

21. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.2` a `REQ-02.9` (concurrencia en el cliente)
    - **qué dice el texto**: cada activación envía una solicitud, pero nada dice qué pasa con activaciones superpuestas. Si la respuesta de la activación A llega después que la de B, la página muestra el IVA y el Total de la entrada anterior junto a la entrada actual. Ninguna cláusula ni exclusión cubre este caso (en «fuera de alcance» figuran los «límites de concurrencia» del servidor, no este).
    - **cómo corregirlo**: agregar una cláusula como «la Página SHALL aplicar solo la respuesta de la última activación y descartar las anteriores» (o deshabilitar el control mientras hay una solicitud en curso), o excluirlo de forma explícita.

22. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-02.1` / `REQ-02.5` a `REQ-02.9`
    - **qué dice el texto**: no se define el contenido inicial de `#iva`, `#total` y `#error-calculo` al cargar la página, ni si se limpian al activar el control antes de recibir la respuesta.
    - **cómo corregirlo**: declarar que los tres elementos empiezan vacíos y qué muestran mientras la solicitud está en curso.

### `REQ-03.1`

23. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-03.1` (glosario: Ruta exacta)
    - **qué dice el texto**: «un path que coincide **byte a byte** con `/` o `/api/calculos-iva`». No dice sobre qué representación se compara. `/api/calculos%2Diva` coincide con la ruta después de decodificar los `%` (el `scope["path"]` de ASGI) y no coincide si se compara el `raw_path`. Un implementador responde `200`/`422` y otro `404`.
    - **cómo corregirlo**: fijar «se compara el path crudo de la línea de solicitud (`raw_path`), sin decodificar porcentajes» (o el criterio contrario, de forma explícita).

### `REQ-03.2`

24. **severidad**: `HIGH`
    - **cláusula o propiedad afectada**: `REQ-03.2` (y por sus guardas `REQ-01.1` a `REQ-01.8`, `REQ-02.1`, `REQ-03.1`, `REQ-03.4` y `REQ-03.5`)
    - **qué dice el texto**: todo el esquema de precedencia depende de «falla no controlada», y el término no está en el glosario. Sin definición, las condiciones de `REQ-01.7` (`422`) y `REQ-03.2` (`500`) se solapan en casos concretos: bytes UTF-8 inválidos en el cuerpo (`UnicodeDecodeError`), un `RecursionError` por JSON muy anidado dentro de 1 KiB, o una excepción de conversión a `Decimal`. Según cómo se interprete «controlada», el mismo request recibe `422` o `500`.
    - **cómo corregirlo**: definir en el glosario «falla no controlada = toda excepción o error que no sea una de las condiciones enumeradas para `404`, `405`, `413` o `422`», y declarar que cualquier error de decodificación o parseo del cuerpo (incluidos UTF-8 inválido y anidamiento excesivo) es una Solicitud de cálculo inválida.

25. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-03.2` / `REQ-03.5`
    - **qué dice el texto**: «antes de enviar una respuesta». No dice si «enviar» empieza con los encabezados o termina con el último byte del cuerpo. Una falla después de enviar los encabezados de un `200` ya no se puede convertir en `500`.
    - **cómo corregirlo**: definir «antes de enviar» como «antes de emitir la línea de estado y los encabezados», y declarar que una falla posterior cierra la conexión.

### `REQ-03.3`

26. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-03.3` (glosario: Identificador de correlación)
    - **qué dice el texto**: «UUID opaco nuevo». No fija versión ni forma canónica (minúsculas, 36 caracteres con guiones, sin llaves). Un test no puede validar el formato del encabezado ni del miembro `correlation_id`.
    - **cómo corregirlo**: «UUID versión 4 en forma canónica de RFC 9562: 36 caracteres hexadecimales en minúscula con guiones».

27. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-03.3` (frente a `design.md`, «Request lifecycle», paso 2)
    - **qué dice el texto**: el diseño devuelve el `500` previo a la decisión de tamaño «con el identificador de correlación **disponible**», lo que admite que no haya uno. `REQ-03.3` exige un identificador en cada respuesta.
    - **cómo corregirlo**: en el diseño, garantizar que el `500` siempre lleve un UUID (generado en el handler final si el middleware no llegó a crearlo) y quitar «disponible».

### `REQ-03.4`

28. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: `REQ-03.4`
    - **qué dice el texto**: «IF ocurre una falla… **y el Sistema puede formar una respuesta**». Ninguna cláusula ni exclusión dice qué pasa cuando no puede formarla (cerrar la conexión, una respuesta del servidor ASGI).
    - **cómo corregirlo**: declarar el comportamiento («cierra la conexión sin respuesta») o excluirlo de forma explícita en «fuera de alcance».

### `PROP-01`

29. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `PROP-01` (frente a `REQ-01.1` y `REQ-01.2`)
    - **qué dice el texto**: la propiedad verifica «el cálculo de dominio» sobre Netos «representados por enteros de 1 a 100000000 centavos». `REQ-01.1` y `REQ-01.2`, en cambio, hablan de los miembros `iva` y `total` **de la respuesta** (strings) a partir del `neto` recibido como string con cero, uno o dos decimales. La estrategia no ejercita el parseo del string (`"100"`, `"100.0"`, `"100.00"`, distintos exponentes de `Decimal`) ni el formateo del DTO. Esos pasos solo tienen ejemplos unitarios, así que la propiedad es más estrecha que las cláusulas que dice validar. El rango, las tres Tasas, la invariante y el oráculo de centavos sí son correctos: `(n·bp + 5000) // 10000` equivale a mitad hacia arriba para positivos.
    - **cómo corregirlo**: generar `neto` como string que cumpla la regex completa (con cero, uno y dos decimales, dentro del rango) y comprobar contra el oráculo los strings `iva` y `total` que devuelve `calcular` (o la API), además del dominio.

### Verificación declarada en el diseño

30. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-02.2` a `REQ-02.9` (`design.md`, «Testing Strategy»)
    - **qué dice el texto**: la única evidencia automatizada es una «inspección estática… [que] no ejecuta JavaScript», más una verificación manual fuera de la suite. Una inspección estática no puede probar conductas de ejecución como «exactamente una solicitud por activación» (un listener registrado dos veces o un reintento pasan la inspección), qué rama corre según el estado, ni el valor final de `textContent` después de la respuesta. Por `testing-tdd.md` §4.2, estas cláusulas quedarían `PARTIAL`.
    - **cómo corregirlo**: declarar el criterio verificable de la inspección (qué AST o qué patrones exactos se aceptan como evidencia de cada cláusula) y admitir de forma explícita en el diseño que la conducta de ejecución se acepta con evidencia manual registrada. Otra opción es reducir las cláusulas a lo que la inspección estática sí puede probar.

31. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: `REQ-01.7` (`design.md`, «Testing Strategy» y `schemas.py`)
    - **qué dice el texto**: para el `422`, el diseño solo promete «categorías de `422`», sin enumerarlas, y no tiene una propiedad sobre el borde de la regex. No menciona `re.fullmatch` ni un caso con salto de línea final (`"100\n"`, `"21\n"`), que `security-policies.md` §3.1 registra como defecto recurrente. Tampoco nombra casos como `"1000000.01"`, `"0.00"`, `"01"`, `"1."`, `".5"`, booleanos, `null` o miembros duplicados.
    - **cómo corregirlo**: enumerar en el diseño las categorías de inválidas del glosario con un caso cada una, incluido el salto de línea final. Exigir `fullmatch` y agregar una propiedad del tipo «para todo string generado: es `200` si y solo si cumple la regex y el rango».

### Transversales

32. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Errores (formato único)
    - **qué dice el texto**: «todos los errores `404`, `405`, `413`, `422` y `500` usan el Problema sanitizado». Las respuestas que genera el servidor ASGI antes de llegar a la aplicación (`400` por línea de solicitud o `Content-Length` mal formados o duplicados, `431` o cierre por encabezados demasiado grandes) no siguen ese formato. Tampoco hay un límite definido para el tamaño de los encabezados, y nada de esto está declarado fuera de alcance.
    - **cómo corregirlo**: excluir de forma explícita los errores de protocolo HTTP que responde el servidor antes de la aplicación, o definir su formato y un límite de encabezados.

33. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Seguridad (logs)
    - **qué dice el texto**: el checklist dice «la Feature no registra cuerpos de solicitud, encabezados, tokens ni datos personales», y el diseño repite la idea. Ninguno de los dos menciona el path ni la query, ni el access log del servidor (uvicorn registra la línea de solicitud con la query), que es justo lo que `security-policies.md` §3.4 marca como defecto recurrente. Un Visitante puede meter datos arbitrarios en la query de `GET /` o en un path inexistente.
    - **cómo corregirlo**: agregar al cierre «no se registran path, query ni la línea de solicitud; el access log del servidor está desactivado» (o definir que se registra solo el path de Ruta exacta y el código).

34. **severidad**: `LOW`
    - **cláusula o propiedad afectada**: Seguridad (encabezados de respuesta)
    - **qué dice el texto**: «la Feature no expone versiones de dependencias ni del servidor». Uvicorn envía `server: uvicorn` sin versión, así que no queda claro si la identidad del servidor está permitida. Tampoco hay un test declarado para este cierre.
    - **cómo corregirlo**: «las respuestas no incluyen los encabezados `Server` ni `X-Powered-By`», con su test en la estrategia de integración.

35. **severidad**: `MEDIUM`
    - **cláusula o propiedad afectada**: Configuración y secretos (checklist transversal §8)
    - **qué dice el texto**: el checklist resuelto no tiene ninguna fila de configuración. `tech.md` declara `DI_JWT_SECRET` obligatoria (al menos 32 caracteres) y `DI_DATABASE_URL`, y `structure.md` arranca con `Settings.desde_entorno()`. Pero `product.md` §6 excluye JWT y base de datos. No se dice si la aplicación sigue exigiendo `DI_JWT_SECRET` para arrancar ni qué pasa al arrancar con un valor inválido o ausente.
    - **cómo corregirlo**: agregar la fila: «variables que lee la Feature: ninguna / las de `tech.md`; arranque sin `DI_JWT_SECRET`: …; los errores de configuración no incluyen valores (`SecretStr`, `from None`)».

## Cláusulas sin hallazgos

`REQ-01.1`, `REQ-01.2`, `REQ-01.4`, `REQ-01.5`, `REQ-02.3` (salvo el hallazgo 13), `REQ-02.4` y `REQ-03.5` son atómicas, verificables, usan EARS correcto y no se contradicen con otras cláusulas. Acceso por objeto, idempotencia, estados, instantes y origen de «ahora» están cerrados con exclusiones válidas en «fuera de alcance» y en `product.md` §6 (el `POST` no cambia estado). No se encontraron contradicciones `CRITICAL`: las guardas de falla y tamaño separan sin solapamiento los disparadores de `413`, `500`, `404`, `405`, `422` y `200`.

**Total: CRITICAL 0 · HIGH 1 · MEDIUM 17 · LOW 17**
