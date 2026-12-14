# Informe de auditoría de especificación — `FEAT-001` (Cálculo de IVA)

- **Alcance**: `requirements.md` v1.1.0, `design.md` y `.kiro/steering/` (`product.md`, `security-policies.md`, `tech.md`, `structure.md`, `testing-tdd.md`, `progress-protocol.md`). Se usó `checklist-transversal.md` como referencia.
- **Criterio**: las exclusiones de `product.md` §6 («Decisiones de la demo») prevalecen sobre el resto de las políticas. Lo que excluyen no se reporta como defecto.
- **Recorrido**: glosario → `REQ-01.1` … `REQ-03.3` → preguntas transversales → `PROP-01`.

## Tabla de precedencia reconstruida

| Operación | Regla | Código | Orden |
| --- | --- | :---: | :---: |
| Toda solicitud | Cuerpo de más de 1024 bytes (`REQ-01.4`) | 413 | 1 |
| Toda solicitud | Path que no es Ruta exacta (`REQ-03.1`) | 404 | 2 |
| `/` y `/api/calculos-iva` | Método no permitido, incluido `OPTIONS` (`REQ-01.6`) | 405 | 3 |
| `POST /api/calculos-iva` | Solicitud de cálculo inválida (`REQ-01.5`) | 422 | 4 |
| `POST /api/calculos-iva` | Solicitud de cálculo válida (`REQ-01.3`) | 200 | 5 |
| `GET /` | Página (`REQ-02.1`) | 200 | 5 |
| Toda solicitud ≤ 1024 bytes | Falla no controlada (`REQ-03.2`) | 500 | **sin definir** |
| — | Autenticación, autorización, existencia de recurso, estado, conflicto o versión | — | Excluidos en «Fuera de alcance» y en `product.md` §6 |

Revisé estos puntos y no encontré hallazgos: acceso por objeto (no hay recursos ni propietarios; está excluido), idempotencia (la única operación `POST` no cambia estado y la idempotencia está excluida), concurrencia y fallas de persistencia (no hay persistencia), instantes y «ahora» (excluidos) y reflejo de entradas en los Problemas (cubierto por la definición de Problema sanitizado y por los tests con marcadores del diseño).

## Hallazgos

1. **severidad**: `CRITICAL`
   **cláusula o propiedad afectada**: `REQ-02.2` frente a `REQ-01.5`
   **qué dice el texto**: `REQ-02.2` se dispara con «un valor de Neto que coincide con la expresión regular de Solicitud de cálculo válida y una Tasa del selector» y exige «mostrar el IVA y el Total del Resultado de cálculo». La expresión regular admite `0`, `0.0`, `0.00` y valores entre `1000000.01` y `9999999.99`, que el rango de la Solicitud de cálculo válida excluye. Para esos valores, `REQ-01.5` obliga a la API a responder `422`, así que no existe un Resultado que mostrar. Las dos cláusulas se solapan y piden resultados observables incompatibles, y `REQ-02.2` no se puede cumplir.
   **cómo corregirlo**: condicionar `REQ-02.2` a «un Neto que forma una Solicitud de cálculo válida» (formato **y** rango) en lugar de «coincide con la expresión regular», y cubrir el resto de los casos con la cláusula del hallazgo 2.

2. **severidad**: `HIGH`
   **cláusula o propiedad afectada**: `REQ-02.2` (comportamiento de la Página ante errores)
   **qué dice el texto**: solo define el camino feliz. Ninguna cláusula dice qué muestra la Página cuando la API responde `422`, `413` o `500`, cuando falla la red, ni qué hace con un Neto que no coincide con la expresión regular (por ejemplo, con coma o espacios, que la Página transmite sin normalizar). Tampoco dice si se borra un resultado anterior. La User Story 3 promete «respuestas públicas predecibles», pero la interfaz queda sin definir.
   **cómo corregirlo**: agregar cláusulas `IF` atómicas, por ejemplo: «IF la API de cálculo responde un estado distinto de `200`, THEN la Página de cálculo SHALL mostrar el texto constante `<mensaje>` en `<elemento>` mediante `textContent` y SHALL vaciar IVA y Total». Fijar el texto exacto y decidir si hay validación previa en el cliente o si siempre se envía.

3. **severidad**: `HIGH`
   **cláusula o propiedad afectada**: «Precedencia de solicitud» y `REQ-03.2` frente a `REQ-01.3`, `REQ-01.5`, `REQ-01.6`, `REQ-02.1` y `REQ-03.1`
   **qué dice el texto**: la precedencia ordena `413 → 404 → 405 → 422` pero no ubica el `500`. `REQ-03.2` se aplica a «una solicitud cuyo cuerpo no supera 1024 bytes», que es la misma condición de las demás cláusulas. Ejemplo: una Solicitud de cálculo válida con una falla no controlada cumple a la vez `REQ-01.3` (`200`) y `REQ-03.2` (`500`). Lo mismo pasa con una falla dentro del parser de una solicitud inválida (`422` o `500`) o dentro del clasificador de rutas (`404` o `500`).
   **cómo corregirlo**: agregar a «Precedencia de solicitud» que una falla no controlada produce `500` y prevalece sobre cualquier resultado que todavía no se haya enviado, y que nunca reemplaza un `413` ya decidido. Reescribir `REQ-01.3`, `REQ-01.5` y `REQ-02.1` con «y no ocurre una falla no controlada», o declarar que `REQ-03.2` prevalece sobre ellas.

4. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: `REQ-01.1`
   **qué dice el texto**: «THE Sistema … SHALL calcular el IVA de cada Solicitud de cálculo válida…». Usa el patrón ubicuo con una condición escondida («de cada Solicitud válida») y un resultado interno («calcular») que no se observa. El valor solo es observable en el miembro `iva` de la respuesta, y ninguna cláusula une ese miembro con la fórmula.
   **cómo corregirlo**: «WHEN la API de cálculo recibe una Solicitud de cálculo válida, THE Sistema … SHALL responder `iva` igual a Neto × Tasa / 100 redondeado a dos decimales con `ROUND_HALF_UP`, en el formato del Resultado de cálculo».

5. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: `REQ-01.2`
   **qué dice el texto**: tiene el mismo defecto de patrón que `REQ-01.1`: «THE Sistema SHALL calcular el Total de cada Solicitud…». La condición está escondida, el resultado es interno y no hay un miembro de respuesta asociado.
   **cómo corregirlo**: «WHEN la API de cálculo recibe una Solicitud de cálculo válida, THE Sistema … SHALL responder `total` igual a la suma exacta de Neto e IVA, con dos decimales».

6. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: `REQ-01.3` y la definición de «Resultado de cálculo»
   **qué dice el texto**: «`tasa` conserva una de las tres representaciones permitidas». El texto no obliga a que `tasa` sea la recibida, así que devolver `"21"` ante una solicitud con `"27"` cumple la letra de la cláusula.
   **cómo corregirlo**: «`tasa` es exactamente el string `tasa` recibido en la solicitud» y «`neto` es el Neto recibido expresado con dos decimales».

7. **severidad**: `LOW`
   **cláusula o propiedad afectada**: `REQ-01.3`
   **qué dice el texto**: exige «`200` con un Resultado de cálculo» pero no fija el media type. `Content-Type: application/json` solo aparece en `design.md`.
   **cómo corregirlo**: agregar a la cláusula «con `Content-Type: application/json`», al igual que `REQ-02.1` fija `text/html; charset=utf-8`.

8. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: `REQ-01.4` (definición de «cuerpo»)
   **qué dice el texto**: «tiene un cuerpo de más de 1024 bytes». No define si se mide el `Content-Length` declarado o los bytes recibidos, ni cómo se tratan `Transfer-Encoding: chunked`, un `Content-Length` inválido o repetido, o un `Content-Encoding` comprimido (tamaño comprimido o descomprimido). El diseño rechaza por el `Content-Length` declarado «sin leer el cuerpo», lo que puede dar un resultado distinto del que pide la cláusula, que habla de bytes del cuerpo.
   **cómo corregirlo**: definir «tamaño del cuerpo» como el mayor entre el `Content-Length` declarado y los bytes efectivamente recibidos, antes de cualquier decodificación. Declarar que `Content-Encoding` no se decodifica (o que se rechaza con `422`) y qué ocurre con un `Content-Length` inválido.

9. **severidad**: `MEDIUM`
   **cláusula o propiedad afectada**: `REQ-01.5`
   **qué dice el texto**: una sola cláusula cubre, a través de la definición «Solicitud de cálculo inválida», unas 17 condiciones distintas (cuerpo ausente, no objeto, JSON malformado, faltante, adicional, repetido, tipo, no ASCII, espacios, formato, rango, Tasa, media type ausente o distinto, `Content-Type` repetido, query). No es atómica: un solo test no la verifica, y la trazabilidad no puede marcarla como cumplida o parcial.
   **cómo corregirlo**: partirla en cláusulas `IF` atómicas (`REQ-01.5a` … `REQ-01.5n`) con el mismo resultado `422 INVALID_CALCULATION_REQUEST`, una por categoría, cada una con su test trazado.

10. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: «Solicitud de cálculo válida» y «Solicitud de cálculo inválida» (`Content-Type`)
    **qué dice el texto**: la definición de válida exige «el valor `application/json`». La de inválida habla de «un media type … distinto de `application/json`». `application/json; charset=utf-8` tiene el media type correcto pero otro valor. `APPLICATION/JSON` también es ambiguo, porque los media types no distinguen mayúsculas (RFC 9110). Según qué definición se lea, el resultado es `200` o `422`.
    **cómo corregirlo**: decidir y escribir uno de dos criterios: comparación exacta byte a byte del valor completo, o media type sin distinguir mayúsculas con una lista cerrada de parámetros admitidos (por ejemplo, solo `charset=utf-8`). Agregar los ejemplos frontera a la definición.

11. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: «Solicitud de cálculo válida» (codificación del cuerpo)
    **qué dice el texto**: no fija la codificación del cuerpo. `json.loads` sobre `bytes` acepta UTF-16, UTF-32 y UTF-8 con BOM. «Caracteres fuera de ASCII» se refiere a los valores, no a los bytes del cuerpo, así que un cuerpo UTF-16 o con BOM puede producir `200` o `422` según la implementación.
    **cómo corregirlo**: «el cuerpo es UTF-8 sin BOM (RFC 8259 §8.1); cualquier otra codificación o un BOM vuelve inválida la solicitud».

12. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: «Solicitud de cálculo válida» (secuencias de escape JSON)
    **qué dice el texto**: exige que el valor de `neto` sea «un string ASCII que coincide por completo» con la expresión regular, pero no dice si eso vale antes o después de decodificar los escapes JSON. `"neto": "\u0031\u0030\u0030"` decodifica a `"100"`: es válido después de decodificar y dudoso antes.
    **cómo corregirlo**: declarar que la validación se aplica al valor decodificado (y que los escapes se aceptan) o que cualquier `\` dentro de `neto` o `tasa` vuelve inválida la solicitud.

13. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: «API de cálculo» y «Solicitud de cálculo inválida» (query vacía)
    **qué dice el texto**: «cualquier parámetro de query, vacío o repetido» vuelve inválida la solicitud. No define si `POST /api/calculos-iva?` (un `?` sin nada después) «contiene query». En ASGI, `query_string` vale `b""` con o sin el `?`, así que la aplicación no puede distinguir ese caso y la cláusula no se puede verificar.
    **cómo corregirlo**: definir «contiene query» como «`query_string` no vacío» y declarar que un `?` final sin contenido equivale a no tener query.

14. **severidad**: `LOW`
    **cláusula o propiedad afectada**: «Solicitud de cálculo válida» (definición de blanco)
    **qué dice el texto**: «Los espacios JSON entre tokens están permitidos». «Espacios» no deja claro si incluye tabulador, LF y CR (el blanco JSON de RFC 8259) o solo U+0020. El diseño habla de «blanco insignificante de JSON», que es más amplio.
    **cómo corregirlo**: «se admite entre tokens exactamente el blanco de RFC 8259: U+0020, U+0009, U+000A y U+000D; cualquier otro carácter, incluidos los espacios Unicode, vuelve inválida la solicitud».

15. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-01.6` (métodos permitidos)
    **qué dice el texto**: «un método distinto del permitido sobre una Ruta exacta». La cláusula no nombra qué método se permite en cada ruta; hay que deducirlo del glosario. No menciona `HEAD`, que FastAPI/Starlette agregan solos para las rutas `GET`.
    **cómo corregirlo**: «el único método permitido en `/` es `GET` y en `/api/calculos-iva` es `POST`; cualquier otro, incluidos `HEAD` y `OPTIONS`, responde `405`».

16. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-01.6` (encabezado `Allow`)
    **qué dice el texto**: no dice si el `405` incluye el encabezado `Allow`, que RFC 9110 §15.5.6 exige y que Starlette emite por defecto.
    **cómo corregirlo**: declarar si el `405` incluye `Allow: GET` o `Allow: POST` según la ruta, o excluirlo de forma explícita.

17. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.7` (atomicidad)
    **qué dice el texto**: «SHALL responder sin encabezados CORS **y** tratar `OPTIONS` según `REQ-01.6`». Son dos resultados en una sola cláusula, y el segundo repite `REQ-01.6`.
    **cómo corregirlo**: dejar `REQ-01.7` solo con la ausencia de encabezados CORS. El tratamiento de `OPTIONS` ya queda cubierto si `REQ-01.6` lo nombra (ver hallazgo 15).

18. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.7` (patrón EARS)
    **qué dice el texto**: usa `WHERE`, que en EARS es para funcionalidades opcionales, sobre una condición de la solicitud («contiene un encabezado `Origin`»). Además limita la ausencia de CORS a las solicitudes con `Origin`, mientras que el glosario («CORS desactivado») la exige siempre.
    **cómo corregirlo**: usar el patrón ubicuo: «THE Sistema … SHALL omitir los encabezados `Access-Control-*` en toda respuesta, con o sin `Origin`».

19. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-01.7`, la fila «¿Se admite CORS?» del checklist y `REQ-03.1`
    **qué dice el texto**: el checklist dice «`OPTIONS` recibe `405` tras el límite global» sin restringirlo a las Rutas exactas, y `REQ-01.7` remite a `REQ-01.6` para «una solicitud» con `Origin` sobre cualquier path. Para `OPTIONS /otra` con `Origin`, `REQ-03.1` pide `404`, mientras que el checklist sugiere `405`.
    **cómo corregirlo**: reescribir la fila del checklist como «`OPTIONS` sobre una Ruta exacta recibe `405`; sobre otro path, `404`».

20. **severidad**: `LOW`
    **cláusula o propiedad afectada**: «CORS desactivado»
    **qué dice el texto**: enumera cuatro encabezados `Access-Control-Allow-*` y omite `Access-Control-Expose-Headers` y `Access-Control-Max-Age`. El diseño dice que se elimina «cualquier encabezado CORS».
    **cómo corregirlo**: definir el conjunto como «todo encabezado cuyo nombre empiece por `Access-Control-`».

21. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-02.1` (query en la Página)
    **qué dice el texto**: la cláusula no dice qué pasa con `GET /?x=1`. Por la definición de Ruta exacta («la query no forma parte del path») se deduce un `200`, pero la cláusula no lo dice y la API sí rechaza la query.
    **cómo corregirlo**: «WHEN `GET /` recibe … con o sin query, THE Sistema SHALL responder `200`…», o rechazar la query de forma explícita.

22. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.2` (atomicidad)
    **qué dice el texto**: «SHALL enviar a la API … sin normalizarlos **y** mostrar el IVA y el Total … mediante `textContent`». Son dos resultados distintos (transmisión literal y presentación segura) que se verifican por separado.
    **cómo corregirlo**: partirla en `REQ-02.2` (envío literal de `input.value` y `select.value`) y `REQ-02.3` (presentación de `iva` y `total` del `200` mediante `textContent`).

23. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-02.2` (verificabilidad de «mostrar»)
    **qué dice el texto**: «mostrar el IVA y el Total» no dice en qué elementos ni con qué texto exacto (el string recibido o un formato regional). El glosario habla de «control de consulta» y el diseño de «botón».
    **cómo corregirlo**: fijar los elementos (por ejemplo, `#iva` y `#total`), que el texto mostrado es el string recibido sin transformar, y unificar el término del control.

24. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-02.2` y la Testing Strategy del diseño
    **qué dice el texto**: la verificación declarada es una «inspección automatizada del HTML» y una «construcción literal del body» comprobada sin ejecutar el script. Ninguna prueba ejecuta el JavaScript, y el stack no incluye un navegador ni un motor JS, así que el envío literal y la escritura con `textContent` no se verifican de forma dinámica.
    **cómo corregirlo**: declarar en `design.md` cómo se ejecuta el script (motor JS o navegador headless, lo que requiere actualizar `tech.md`), o reducir la cláusula a lo que la inspección estática puede probar y dejarlo explícito.

25. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: «Ruta exacta» (`REQ-03.1`)
    **qué dice el texto**: «coincide byte a byte» no dice contra qué representación se compara: el `raw_path` o el `path` decodificado de ASGI. `/api/calculos%2Diva` y `/%2F` dan `404` en un caso y coinciden en el otro.
    **cómo corregirlo**: «la comparación se hace sobre el path crudo (`raw_path`), sin decodificar porcentajes; cualquier `%` en el path responde `404`», o la alternativa elegida.

26. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-03.2` (fallas con cuerpo grande)
    **qué dice el texto**: se limita a solicitudes «cuyo cuerpo no supera 1024 bytes». Una falla no controlada mientras se procesa una solicitud de más de 1024 bytes (por ejemplo, dentro del middleware de tamaño o al construir el `413`) no tiene respuesta definida.
    **cómo corregirlo**: quitar la condición de tamaño de `REQ-03.2` y apoyarse en la precedencia del hallazgo 3.

27. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.3` e «Identificador de correlación» (forma canónica)
    **qué dice el texto**: «UUID opaco nuevo». No fija versión, mayúsculas ni formato textual (36 caracteres con guiones, sin llaves ni prefijo `urn:uuid:`). Un test no puede validar el formato.
    **cómo corregirlo**: «UUID versión 4 en forma canónica minúscula de RFC 9562, 36 caracteres `8-4-4-4-12`, idéntico en `X-Correlation-ID` y en `correlation_id`».

28. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `REQ-03.3` y la fila «¿Hay formato de error único?» del checklist
    **qué dice el texto**: «Todas las respuestas incluyen el identificador» y «todos los errores … usan el Problema sanitizado». Las respuestas que genera el servidor ASGI antes de llegar a la aplicación (HTTP malformado → `400`, encabezados demasiado grandes → `431`, `Content-Length` inválido) no pueden cumplir ninguna de las dos cosas, y ninguna cláusula ni exclusión las menciona.
    **cómo corregirlo**: declarar en «Fuera de alcance» que las respuestas emitidas por el servidor HTTP antes de la aplicación no siguen el contrato, o definir su tratamiento.

29. **severidad**: `LOW`
    **cláusula o propiedad afectada**: «Problema sanitizado» (tipo de `status`)
    **qué dice el texto**: enumera `413`, `422`, etc., sin decir si `status` es un número JSON o un string.
    **cómo corregirlo**: «`status` es un entero JSON igual al estado HTTP» (RFC 9457 §3.1.2).

30. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: fila «¿Qué datos se registran en logs?» del checklist y Error Handling del diseño
    **qué dice el texto**: excluye cuerpos, encabezados, tokens y datos personales, pero no menciona path, query string ni los valores recibidos. El access log de uvicorn registra path y query por defecto, y `security-policies.md` §3.4 lo señala como defecto recurrente. Con eso, una query arbitraria enviada a la API termina en los logs.
    **cómo corregirlo**: agregar «no se registran path, query, valores de `neto` y `tasa` ni mensajes de excepción; el access log nativo está desactivado o reemplazado por uno que registra solo método, Ruta exacta o `<otra>`, estado y `correlation_id`».

31. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Checklist transversal (logs y encabezados de respuesta)
    **qué dice el texto**: los cierres «la Feature no registra…» y «no expone versiones … en encabezados» son definiciones del checklist sin una cláusula `REQ-XX`. Por `testing-tdd.md` §4.2 toda cláusula tiene un test trazado, y estas obligaciones no tienen identificador ni test.
    **cómo corregirlo**: convertirlas en cláusulas EARS (por ejemplo, `REQ-03.4` para encabezados sin versión ni identidad del servidor y `REQ-03.5` para el contenido de los logs) y declarar su verificación en el diseño.

32. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: Seguridad y configuración (variables de entorno)
    **qué dice el texto**: `tech.md` declara `DI_JWT_SECRET` obligatoria (mínimo 32 caracteres) y `DI_DATABASE_URL`, y `structure.md` arma la app con `Settings.desde_entorno()`. La spec excluye JWT y persistencia pero no dice si la Feature exige esas variables para arrancar ni qué pasa sin ellas. El checklist transversal §8 queda sin cerrar.
    **cómo corregirlo**: agregar al checklist «la Feature no lee variables de entorno; la app arranca sin `DI_JWT_SECRET` ni `DI_DATABASE_URL`», o declarar cuáles siguen siendo obligatorias y el error de arranque (sin valores, `SecretStr`).

33. **severidad**: `LOW`
    **cláusula o propiedad afectada**: fila «¿Qué revelan los encabezados de respuesta?» del checklist
    **qué dice el texto**: solo prohíbe exponer versiones. uvicorn emite `server: uvicorn` por defecto, que identifica el servidor sin versión, y el checklist transversal §9 pregunta por «versiones o el servidor».
    **cómo corregirlo**: «las respuestas no incluyen el encabezado `Server` ni `X-Powered-By`» (por ejemplo, con `server_header=False` en uvicorn).

34. **severidad**: `LOW`
    **cláusula o propiedad afectada**: Página de cálculo (encabezados de seguridad)
    **qué dice el texto**: la Página ejecuta JavaScript propio «sin recursos externos», pero no se define ninguna `Content-Security-Policy` ni `X-Content-Type-Options` que haga cumplir esa restricción en el navegador.
    **cómo corregirlo**: definir encabezados constantes para `GET /` (por ejemplo, `Content-Security-Policy: default-src 'self'` y `X-Content-Type-Options: nosniff`) o excluirlos de forma explícita.

35. **severidad**: `LOW`
    **cláusula o propiedad afectada**: «Fuera de alcance» de `requirements.md`
    **qué dice el texto**: excluye «límites de concurrencia» pero no «límites de tasa» (rate limiting), que `product.md` §6 sí excluye. Lo que el cliente firma no refleja esa decisión.
    **cómo corregirlo**: agregar «límites de tasa» a «Fuera de alcance».

36. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `design.md`, componente `presentation/schemas.py`
    **qué dice el texto**: «Validar los strings admitidos sin normalizarlos» con Pydantic v2 `strict=True`, sin decir cómo se ancla la expresión regular. El `pattern` de Pydantic v2 busca coincidencias sin anclar, y `security-policies.md` §3.1 exige `re.fullmatch` o `\A…\Z`. Sin anclaje, `"100abc"` pasaría la validación.
    **cómo corregirlo**: especificar en el diseño `re.fullmatch` (o el patrón `^(?:0|[1-9][0-9]{0,6})(?:\.[0-9]{1,2})?$` con el motor de Pydantic, que no acepta `\n` final) y un test con `"100\n"` y `"100abc"`.

37. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `design.md`, tabla de componentes (`wiring.py`)
    **qué dice el texto**: marca `src/demo_iva/wiring.py` como `MOD`, pero `structure.md` §1 dice que desde el Día 0 solo existen `app.py`, `tables.py` y `shared/db.py`.
    **cómo corregirlo**: marcarlo como `NEW` o confirmar que ya existe.

38. **severidad**: `MEDIUM`
    **cláusula o propiedad afectada**: `PROP-01` (estrategia)
    **qué dice el texto**: el enunciado cubre «Netos válidos», pero la estrategia los genera como «enteros de 1 a 100000000 centavos», es decir, siempre con exponente `-2`. Los Netos válidos también llegan con escala 0 o 1 (`Decimal("100")`, `Decimal("100.5")`), que el dominio recibe tal cual porque la API no normaliza. Esas escalas quedan solo en los ejemplos unitarios, y la estrategia es más estrecha que el dominio declarado (`testing-tdd.md` §2: propiedad `WEAK`).
    **cómo corregirlo**: generar el Neto como `Decimal` del string con 0, 1 o 2 decimales (por ejemplo, centavos más `st.sampled_from` de la representación válida que exista para ese valor) y comparar contra el oráculo en centavos.

39. **severidad**: `LOW`
    **cláusula o propiedad afectada**: `REQ-01.5` y `REQ-01.3` (frontera de validación)
    **qué dice el texto**: la frontera entre `200` y `422` se verifica solo con «categorías de `422`», es decir, con ejemplos. No hay una propiedad sobre el espacio de strings de `neto` que compare la decisión con un oráculo independiente del formato y el rango.
    **cómo corregirlo**: agregar `PROP-02`: para todo string generado (ASCII y Unicode, con blancos y escapes), la API responde `200` si y solo si el oráculo del test (expresión regular anclada y rango en centavos) lo acepta; si no, responde `422`.

---

**Total: CRITICAL 1 · HIGH 2 · MEDIUM 22 · LOW 14**
