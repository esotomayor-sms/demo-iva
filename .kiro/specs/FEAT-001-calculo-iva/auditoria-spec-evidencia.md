# Informe de auditoría de especificación — `FEAT-001` (requirements v1.2.0 + design.md)

Alcance: `requirements.md`, `design.md`, `.kiro/steering/*.md` y `checklist-transversal.md`. No se modificó ningún archivo del producto. Que no haya código ni tests no se reporta.

## Tabla de precedencia reconstruida

Fuentes: glosario «Precedencia de solicitud», CLR-03, fila del checklist transversal y diseño §«Request lifecycle and precedence».

| Orden | Regla | Código | Operaciones | Cláusula |
| :---: | --- | --- | --- | --- |
| 0 | Generación del identificador de correlación | — | todas | REQ-03.3 (no define qué pasa si falla) |
| 1 | Cuerpo > 1024 bytes | `413 REQUEST_BODY_TOO_LARGE` | todas | REQ-01.4 |
| 2 | Falla no controlada posterior a la decisión «cuerpo ≤ 1024» | `500 INTERNAL_SERVER_ERROR` | todas | REQ-03.2 (la prioridad sobre 3–5 solo figura en el glosario) |
| 3 | Path ≠ Ruta exacta | `404 ROUTE_NOT_FOUND` | todas | REQ-03.1 |
| 4 | Método no permitido sobre Ruta exacta (incl. `OPTIONS`, `HEAD`) | `405 METHOD_NOT_ALLOWED` | `/`, `/api/calculos-iva` | REQ-01.6, REQ-01.7 |
| 5 | Solicitud de cálculo inválida (query, media type, JSON, miembros, formato, rango, tasa) | `422 INVALID_CALCULATION_REQUEST` | `POST /api/calculos-iva` | REQ-01.5 |
| 6 | Éxito | `200` | `GET /`, `POST /api/calculos-iva` | REQ-02.1, REQ-01.3 |
| — | Autenticación, autorización, existencia de recurso, estado, conflicto/versión, idempotencia | excluidas | — | «Fuera de alcance» + `product.md` §6 |

Los niveles 3, 4 y 5 son disjuntos por cómo están escritas sus condiciones, así que entre ellos no hay contradicción. Dentro del nivel 5 todas las causas producen el mismo código, así que su orden interno no cambia el resultado. Los huecos que quedan son una falla anterior o simultánea a la decisión de tamaño (hallazgo 19) y la prioridad del `500`, que se declara fuera de las cláusulas (hallazgo 28).

Cierres transversales que se verificaron sin hallazgo: autenticación, autorización, acceso por objeto/BOLA, propietario, idempotencia (el `POST` no cambia estado y la idempotencia está excluida de forma explícita), persistencia, control de versiones, fallas de persistencia, instantes y «ahora», estados, listados y paginación, documentación interactiva y `/health`.

## Hallazgos

### Cláusulas

1. **severidad**: MEDIUM
   **cláusula**: `REQ-01.1`
   **qué dice el texto**: «THE Sistema … SHALL calcular el IVA de cada Solicitud de cálculo válida como Neto por Tasa dividido por 100…». «Calcular» es una acción interna. La cláusula no dice dónde se observa el valor y mete un disparador («cada Solicitud válida») dentro de un patrón ubicuo.
   **cómo corregirlo**: «WHEN la API de cálculo recibe una Solicitud de cálculo válida, THE Sistema SHALL responder un Resultado de cálculo cuyo miembro `iva` es igual a Neto × Tasa / 100 redondeado a dos decimales con mitad hacia arriba.»

2. **severidad**: MEDIUM
   **cláusula**: `REQ-01.2`
   **qué dice el texto**: «SHALL calcular el Total … como la suma exacta de Neto e IVA». Tiene el mismo problema que REQ-01.1: no hay un resultado observable y el disparador está escondido en un patrón ubicuo.
   **cómo corregirlo**: «WHEN … Solicitud de cálculo válida, THE Sistema SHALL responder `total` igual a la suma exacta de `neto` e `iva` de la misma respuesta.»

3. **severidad**: HIGH
   **cláusula**: `REQ-01.3` (y la definición «Resultado de cálculo»)
   **qué dice el texto**: «responder `200` con un Resultado de cálculo». La definición solo fija el formato de los miembros, y para `tasa` dice que «conserva una de las tres representaciones permitidas». Una respuesta con `tasa: "27"` para una entrada `"21"`, o con `neto` distinto del recibido, cumple el texto.
   **cómo corregirlo**: Ligar los valores a la entrada. `neto` es el valor recibido formateado con dos decimales, y `tasa` es idéntico byte a byte al string recibido. Mejor todavía, escribirlo como cláusulas propias, una por miembro.

4. **severidad**: MEDIUM
   **cláusula**: `REQ-01.3`
   **qué dice el texto**: No fija el media type del `200`. El diseño agrega `Content-Type: application/json`, pero el requisito no lo exige, mientras que los Problemas y la Página sí tienen media type obligatorio.
   **cómo corregirlo**: Agregar «… con `Content-Type: application/json`» (o la variante con `charset`, pero una sola y explícita).

5. **severidad**: MEDIUM
   **cláusula**: `REQ-01.4`
   **qué dice el texto**: «tiene un cuerpo de más de 1024 bytes». El texto no dice si cuenta el `Content-Length` declarado o los bytes recibidos, ni cómo se mide con `Transfer-Encoding: chunked` o con `Content-Encoding`. El diseño decide por su cuenta: si `Content-Length` > 1024 rechaza sin leer, y si no, cuenta bytes. Esa regla de medición no está en el requisito.
   **cómo corregirlo**: Definir «tamaño del cuerpo». Por ejemplo: el mayor entre el `Content-Length` declarado y los bytes recibidos después de quitar la codificación de transferencia, sin descomprimir `Content-Encoding`. Llevar esa definición al requisito.

6. **severidad**: MEDIUM
   **cláusula**: `REQ-01.5`
   **qué dice el texto**: Una sola cláusula cubre, a través de la definición de «Solicitud de cálculo inválida», unas quince causas distintas: cuerpo ausente, no objeto, JSON malformado, miembro faltante/extra/repetido, tipo, ASCII, espacios, formato, rango, tasa, media type ausente/distinto/repetido y query. No es atómica, y un solo test no la cubre, así que queda `PARTIAL` según `testing-tdd.md` §4.2.
   **cómo corregirlo**: Partirla en cláusulas por categoría (query, `Content-Type`, sintaxis JSON, conjunto de miembros, tipo, formato de `neto`, rango de `neto`, valor de `tasa`), todas con el mismo `422`.

7. **severidad**: LOW
   **cláusula**: `REQ-01.6`
   **qué dice el texto**: «responder `405` con el Problema sanitizado». No menciona el encabezado `Allow`, que RFC 9110 §15.5.6 exige en un `405`.
   **cómo corregirlo**: Agregar «e incluir `Allow: GET` para `/` y `Allow: POST` para `/api/calculos-iva`», o declarar su omisión en «fuera de alcance».

8. **severidad**: LOW
   **cláusula**: `REQ-01.6`
   **qué dice el texto**: `HEAD` es «un método distinto del permitido» y recibe un `405` con cuerpo Problema. Pero una respuesta a `HEAD` no puede llevar cuerpo (RFC 9110 §9.3.2).
   **cómo corregirlo**: Precisar que ante `HEAD` la respuesta lleva estado, encabezados y `X-Correlation-ID`, sin cuerpo.

9. **severidad**: MEDIUM
   **cláusula**: `REQ-01.7`
   **qué dice el texto**: «SHALL responder sin encabezados CORS **y** tratar `OPTIONS` según `REQ-01.6`». Son dos resultados en una cláusula, y el segundo repite lo que REQ-01.6 ya cubre.
   **cómo corregirlo**: Dejar solo la ausencia de encabezados CORS. El caso `OPTIONS` → `405` ya está en REQ-01.6. Si se quiere explícito, va en una cláusula aparte.

10. **severidad**: MEDIUM
    **cláusula**: `REQ-01.7`
    **qué dice el texto**: «WHERE una solicitud contiene un encabezado `Origin`». `WHERE` es el patrón EARS para funcionalidades opcionales, no para condiciones de una solicitud. Además, la cláusula restringe la garantía a solicitudes con `Origin`: sin `Origin`, ninguna cláusula prohíbe encabezados CORS (la definición «CORS desactivado» no aparece en ninguna cláusula).
    **cómo corregirlo**: Hacerla ubicua: «THE Sistema SHALL NOT incluir encabezados CORS en ninguna respuesta».

11. **severidad**: MEDIUM
    **cláusula**: `REQ-01.7` / definición «CORS desactivado»
    **qué dice el texto**: «sin encabezados CORS». La definición enumera solo cuatro `Access-Control-Allow-*`. Quedan sin cubrir `Access-Control-Expose-Headers`, `Access-Control-Max-Age` y `Access-Control-Allow-Private-Network`. El diseño, en cambio, dice «elimina cualquier encabezado CORS».
    **cómo corregirlo**: Definir «encabezado CORS» como todo encabezado de respuesta cuyo nombre empiece, sin distinguir mayúsculas, por `Access-Control-`, y usar ese término en la cláusula.

12. **severidad**: MEDIUM
    **cláusula**: `REQ-02.1` / definición «Página de cálculo»
    **qué dice el texto**: La Página tiene «un selector de Tasa». Ni la definición ni la cláusula exigen que el selector tenga exactamente las opciones `21`, `10.5` y `27`, ni que no haya recursos externos ni paso de build. Esas restricciones están en `product.md` §6 y en el diseño, que además declara tests de «tasas cerradas» y «ausencia de recursos externos» sin un requisito al que trazarlos.
    **cómo corregirlo**: Agregar cláusulas: el `select` ofrece exactamente esos tres valores y en ese orden; el documento no referencia URLs externas (`src`, `href`, `@import`, `url()`).

13. **severidad**: HIGH
    **cláusula**: `REQ-02.2`
    **qué dice el texto**: Solo cubre el caso en que los textos «forman una Solicitud de cálculo válida completa». No hay cláusula para un Neto vacío, con coma, con espacios o fuera de rango. No se sabe si la Página envía igual (y recibe `422` → REQ-02.4/02.5), si valida del lado del cliente y muestra otro mensaje, o si no hace nada. El resultado que ve el Visitante queda indefinido.
    **cómo corregirlo**: Que el cliente decida y quede escrito en una cláusula. Por ejemplo: «WHEN el Visitante activa el control de consulta, THE Página SHALL enviar los textos tal cual, cualesquiera sean». Otra opción es una cláusula de validación en el cliente con su mensaje exacto.

14. **severidad**: MEDIUM
    **cláusula**: `REQ-02.2`
    **qué dice el texto**: «enviar … sin normalizarlos». «Normalizar» no está definido en el requisito; solo CLR-02 y el diseño lo concretan (`trim`, conversión numérica, coma). Además, la condición «textos … que forman una Solicitud de cálculo válida completa» incluye partes que el Visitante no controla (método, `Content-Type`, query, tamaño).
    **cómo corregirlo**: Expresar el resultado como un invariante verificable: «enviar `POST /api/calculos-iva` con `Content-Type: application/json` y un objeto cuyo `neto` es idéntico a `input.value` y cuyo `tasa` es idéntico a `select.value`». La condición pasa a ser «WHEN el Visitante activa el control de consulta».

15. **severidad**: MEDIUM
    **cláusula**: `REQ-02.3`
    **qué dice el texto**: Ante un `200` solo asigna `#iva` y `#total`. Si una consulta anterior falló, `#error-calculo` sigue mostrando «No se pudo calcular el IVA.» junto a un resultado correcto.
    **cómo corregirlo**: Agregar una cláusula: «WHEN la Página recibe un Resultado con `200`, THE Página SHALL vaciar `#error-calculo.textContent`».

16. **severidad**: MEDIUM
    **cláusula**: `REQ-02.3` / `REQ-02.4`
    **qué dice el texto**: REQ-02.3 exige «un Resultado de cálculo con estado `200`». REQ-02.4 y REQ-02.5 cubren «estado distinto de `200`» o una Falla de red, definida como «antes de recibir una respuesta HTTP». Un `200` cuyo cuerpo no es un Resultado válido, o cuya lectura falla después de los encabezados, no cae en ninguna de las tres cláusulas.
    **cómo corregirlo**: Ampliar la condición de error: «estado distinto de `200`, cuerpo que no es un Resultado de cálculo, o falla al leer la respuesta».

17. **severidad**: MEDIUM
    **cláusula**: `REQ-02.4`
    **qué dice el texto**: «IF … recibe … un estado distinto de `200` **o** detecta una Falla de red». Son dos condiciones en una cláusula.
    **cómo corregirlo**: Partirla en REQ-02.4a (estado ≠ `200`) y REQ-02.4b (Falla de red), cada una con el mismo resultado.

18. **severidad**: MEDIUM
    **cláusula**: `REQ-02.5`
    **qué dice el texto**: Tiene la misma disyunción «estado distinto de `200` o … Falla de red».
    **cómo corregirlo**: Partirla en dos cláusulas atómicas.

19. **severidad**: HIGH
    **cláusula**: `REQ-03.2` (precedencia)
    **qué dice el texto**: El `500` cubre solo fallas «después de que el Sistema decide que el cuerpo no supera 1024 bytes». Ninguna cláusula dice qué se responde ante una falla no controlada anterior o simultánea a esa decisión: una excepción al generar el identificador de correlación, en el middleware de tamaño o al leer el flujo del cuerpo. Tampoco dice si en ese caso gana `413` o `500`.
    **cómo corregirlo**: Agregar: «IF ocurre una falla no controlada antes de decidir el tamaño del cuerpo, THEN … `500 INTERNAL_SERVER_ERROR`». Si se considera inalcanzable, declararlo en «fuera de alcance».

20. **severidad**: MEDIUM
    **cláusula**: `REQ-03.3`
    **qué dice el texto**: «SHALL incluir un Identificador de correlación en cada respuesta». A través de la definición, la cláusula arrastra cuatro comportamientos: un UUID nuevo por respuesta, el encabezado `X-Correlation-ID`, el miembro `correlation_id` igual al encabezado en los Problemas, y que se ignora el valor entrante. No es atómica.
    **cómo corregirlo**: Partirla en cuatro cláusulas: encabezado en toda respuesta, valor nuevo por respuesta, igualdad encabezado↔`correlation_id` en Problemas, e independencia del `X-Correlation-ID` recibido.

21. **severidad**: LOW
    **cláusula**: `REQ-03.3` / definición «Identificador de correlación»
    **qué dice el texto**: «UUID opaco nuevo». No fija la forma canónica: versión, minúsculas, con guiones, sin llaves ni prefijo `urn:uuid:`.
    **cómo corregirlo**: Fijar, por ejemplo, «UUIDv4 en forma canónica de 36 caracteres en minúsculas con guiones (RFC 9562)».

### Definiciones y validación de entradas

22. **severidad**: MEDIUM
    **cláusula**: Definición «Ruta exacta» (afecta REQ-03.1 y REQ-01.6)
    **qué dice el texto**: «un path que coincide byte a byte con `/` o `/api/calculos-iva`». No dice si se compara el path crudo o el decodificado. `/api%2Fcalculos-iva` o `/api/calculos%2Diva` decodifican a la Ruta exacta: con el path crudo responden `404`, con el decodificado `405`/`422`/`200`. En ASGI, `path` llega decodificado y `raw_path` crudo.
    **cómo corregirlo**: Declarar que se compara el path crudo (`raw_path`) sin decodificar y que todo `%XX` en el path produce `404`.

23. **severidad**: MEDIUM
    **cláusula**: Definición «API de cálculo» / «Solicitud de cálculo inválida»
    **qué dice el texto**: «no contiene query … cualquier parámetro de query, vacío o repetido». No dice qué pasa con un `?` solo (`/api/calculos-iva?`). En ASGI, `query_string` vale `b""` tanto con `?` como sin él, así que el requisito pide una distinción que la plataforma no ofrece.
    **cómo corregirlo**: Definir «query» como `query_string` no vacío y declarar que `?` sin contenido equivale a sin query. La alternativa es exigir el análisis de `raw_path`/request-target y decirlo.

24. **severidad**: MEDIUM
    **cláusula**: Definición «Solicitud de cálculo válida» (media type)
    **qué dice el texto**: «exactamente un encabezado `Content-Type` con el valor `application/json`». No dice cómo se comparan las mayúsculas (los media types no distinguen mayúsculas según RFC 9110), los parámetros (`; charset=utf-8`) ni los espacios. Según la interpretación, `Application/JSON` y `application/json; charset=utf-8` dan `200` o `422`.
    **cómo corregirlo**: Fijar la comparación, por ejemplo «valor idéntico byte a byte a `application/json`, sin parámetros», o la regla insensible a mayúsculas con los parámetros admitidos.

25. **severidad**: MEDIUM
    **cláusula**: Definición «Solicitud de cálculo válida» (codificación del cuerpo)
    **qué dice el texto**: «contiene un objeto JSON». No exige UTF-8 ni dice qué pasa con un BOM. El diseño usa el lector JSON de Python, y `json.loads` sobre `bytes` acepta UTF-16/UTF-32 y el BOM UTF-8, así que esos cuerpos darían `200`.
    **cómo corregirlo**: Agregar «el cuerpo es UTF-8 sin BOM (RFC 8259 §8.1); cualquier otra codificación o un BOM es Solicitud inválida».

26. **severidad**: LOW
    **cláusula**: Definición «Solicitud de cálculo válida» (escapes JSON)
    **qué dice el texto**: «El valor de `neto` es un string ASCII que coincide…». No dice si la regla se aplica al texto crudo o al valor decodificado. Por ejemplo, `"\u0031\u0030\u0030"` decodifica a `"100"`.
    **cómo corregirlo**: Declarar que la validación se hace sobre el valor decodificado (y que entonces los escapes se aceptan) o que los escapes `\u` dentro de los valores invalidan la solicitud.

27. **severidad**: MEDIUM
    **cláusula**: Definición «Problema sanitizado»
    **qué dice el texto**: Enumera `status` con los valores `413`, `422`… pero no fija su tipo JSON (número o string). Tampoco fija el tipo de `correlation_id`.
    **cómo corregirlo**: «`status` es un entero JSON igual al estado HTTP; `correlation_id` es un string igual al `X-Correlation-ID` de la respuesta».

### Transversales

28. **severidad**: MEDIUM
    **cláusula**: Precedencia (REQ-03.2 frente a REQ-01.3, REQ-01.5, REQ-01.6, REQ-02.1 y REQ-03.1)
    **qué dice el texto**: Que el `500` «prevalece sobre cualquier resultado pendiente» solo está en la definición «Precedencia de solicitud», en CLR-03 y en el checklist. Ninguna cláusula usa ese término. Leídas solas, REQ-01.3 («Solicitud válida → `200`») y REQ-03.2 («falla no controlada → `500`») se solapan con resultados distintos.
    **cómo corregirlo**: Mover la precedencia a cláusulas. Por ejemplo, agregar a REQ-03.2 «… en lugar de cualquier otra respuesta pendiente», o condicionar REQ-01.3/01.5/01.6/02.1/03.1 con «y no ocurre una falla no controlada».

29. **severidad**: MEDIUM
    **cláusula**: Errores — formato único
    **qué dice el texto**: El conjunto cerrado es `404/405/413/422/500`. No dice nada de los errores que genera la capa del servidor ASGI antes de la aplicación: `400` por `Content-Length` inválido o duplicado, `414`, `431` por encabezados grandes. Uvicorn los responde en texto plano, sin Problema y sin `X-Correlation-ID`, contra REQ-03.3 «cada respuesta».
    **cómo corregirlo**: Declarar en «fuera de alcance» las respuestas que emite el servidor antes de la aplicación, o exigir que también sean Problemas sanitizados y agregar sus códigos al conjunto.

30. **severidad**: LOW
    **cláusula**: Validación de entradas — tamaños
    **qué dice el texto**: Solo hay un límite para el cuerpo (1024 bytes). No hay largo máximo para el request-target (path + query) ni para los encabezados, que la aplicación lee (`Content-Type`, `Origin`).
    **cómo corregirlo**: Fijar los topes (por ejemplo, path + query ≤ 2048 bytes) o declarar que se usan los límites por defecto del servidor y cuáles son.

31. **severidad**: MEDIUM
    **cláusula**: Seguridad — logs (checklist transversal y diseño §Error Handling)
    **qué dice el texto**: «no registra cuerpos de solicitud, encabezados, tokens ni datos personales». No menciona el path, la query ni el access log del servidor, que por defecto registra path y query string (`security-policies.md` §3.4). La query puede llevar datos arbitrarios del cliente.
    **cómo corregirlo**: Agregar: «los logs no incluyen path, query ni request-target; el access log nativo del servidor está desactivado o redactado».

32. **severidad**: MEDIUM
    **cláusula**: Seguridad y configuración — variables de entorno
    **qué dice el texto**: La spec no dice qué variables de entorno necesita la app. `tech.md` declara `DI_JWT_SECRET` obligatoria y `DI_DATABASE_URL`, y `structure.md` arranca con `Settings.desde_entorno()`. La Feature excluye JWT y base de datos, pero no aclara si el arranque sigue exigiendo el secreto ni qué pasa con un valor inválido.
    **cómo corregirlo**: Cerrar la pregunta: «la Feature no lee variables de entorno» o «sigue exigiendo `DI_JWT_SECRET` …, y con un valor inválido el arranque falla sin mostrar el valor». Si se excluye, ponerlo en «fuera de alcance».

33. **severidad**: LOW
    **cláusula**: Seguridad — encabezados de respuesta (checklist)
    **qué dice el texto**: «no expone versiones de dependencias ni del servidor». Prohíbe versiones, pero no la identidad del servidor (`server: uvicorn`, que se envía por defecto), y el checklist pregunta por las dos.
    **cómo corregirlo**: «Las respuestas no incluyen encabezados `Server` ni `X-Powered-By`».

34. **severidad**: MEDIUM
    **cláusula**: Concurrencia en la Página (REQ-02.2 a REQ-02.5)
    **qué dice el texto**: Nada dice qué pasa si el Visitante consulta dos veces y las respuestas llegan en otro orden. La Página mostraría el IVA y el Total de una consulta anterior junto a un Neto distinto en el campo, y como no muestra el `neto` devuelto, el Visitante no puede notar la diferencia. Esto choca con el objetivo de negocio del Total «al centavo».
    **cómo corregirlo**: Agregar una cláusula: «la Página aplica solo la respuesta de la última consulta emitida y descarta las anteriores» (o deshabilita el control mientras hay una consulta pendiente).

35. **severidad**: LOW
    **cláusula**: Definición «Falla de red»
    **qué dice el texto**: Una Falla de red es un «rechazo … antes de recibir una respuesta HTTP». No hay tiempo máximo de espera, así que una consulta colgada deja la Página sin resultado ni mensaje de forma indefinida.
    **cómo corregirlo**: Fijar un tiempo de espera (por ejemplo, 10 s) y tratar su vencimiento como Falla de red, o declarar la ausencia de timeout.

36. **severidad**: LOW
    **cláusula**: Checklist transversal — «¿Cada cláusula tiene estrategia de prueba?»
    **qué dice el texto**: La fila enumera REQ-01.1–01.2, REQ-01.3–01.7, REQ-02.2–02.5 y REQ-03.1–03.3, pero omite `REQ-02.1`. El diseño sí lo cubre en los tests de página.
    **cómo corregirlo**: Incluir `REQ-02.1` en la fila, con pruebas de integración.

37. **severidad**: HIGH
    **cláusula**: Verificación de `REQ-02.2` a `REQ-02.5`
    **qué dice el texto**: El checklist dice que tendrán «inspecciones automatizadas del HTML y JavaScript entregado», y el diseño los ubica en `tests/integration/test_calculo_iva_page.py` con TestClient. Esas cláusulas describen comportamiento en tiempo de ejecución del navegador: el cuerpo enviado, las asignaciones a `textContent` según el estado y el manejo de la Falla de red. Ninguna de las dos herramientas ejecuta JavaScript, y `tech.md` no incluye un motor de JS ni un navegador headless. Una inspección textual no demuestra el comportamiento.
    **cómo corregirlo**: Declarar una verificación ejecutable, por ejemplo un navegador headless o un intérprete JS con `fetch` simulado que cubra `200`, `422`, `500` y el rechazo de red, y agregar esa dependencia a `tech.md`. Otra opción es aceptar de forma explícita en la spec que esas cláusulas se verifican por inspección, con criterios concretos.

38. **severidad**: MEDIUM
    **cláusula**: `design.md` — Decisiones clave / `schemas.py` (REQ-01.5)
    **qué dice el texto**: «Pydantic v2 con `strict=True` y `extra="forbid"` completa la validación». El diseño no dice cómo se ancla la expresión regular de `neto`. El `pattern` de Pydantic no ancla por sí solo, y `security-policies.md` §3.1 registra como defecto recurrente aceptar `"100\n"` u otros sufijos.
    **cómo corregirlo**: Fijar en el diseño `re.fullmatch` (o `\A…\Z` explícitos) y agregar a los tests de `422` los casos con salto de línea final y con prefijo o sufijo.

### Propiedades

39. **severidad**: MEDIUM
    **cláusula**: `PROP-01`
    **qué dice el texto**: Cita REQ-01.1 y REQ-01.2 y es una invariante con un oráculo independiente. La estrategia cubre el rango numérico completo (1–100000000 centavos) y las tres tasas. Pero REQ-01.1 y REQ-01.2 hablan de «cada Solicitud de cálculo válida», y la propiedad solo ejercita `calcular_iva` con un `Decimal` ya construido. Quedan fuera las formas textuales admitidas por la expresión regular (`"100"`, `"100.0"`, `"100.00"`, `"0.5"`), la conversión string→`Decimal` y el formateo del DTO (dos decimales, sin exponente), que solo se prueban con ejemplos. Respecto del dominio que declaran los requisitos, la propiedad es débil.
    **cómo corregirlo**: Generar `neto` como string con 0, 1 o 2 decimales sobre todo el rango y verificar sobre `calcular` (o sobre la API). Los miembros `neto`, `iva` y `total` deben cumplir `(?:0|[1-9][0-9]*)\.[0-9]{2}`, `neto` debe valer lo mismo que la entrada, `tasa` debe ser idéntica a la recibida, y `iva`/`total` deben coincidir con el oráculo de centavos.

## Total

CRITICAL: 0 · HIGH: 4 · MEDIUM: 27 · LOW: 8
