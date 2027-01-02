# Guion de Exposición Sincronizado (3 Expositores · 25 Minutos Exactos)

**Presentación interactiva:** [slides-interactive/index.html](../slides-interactive/index.html) (16 diapositivas principales · 5 anexos de Q&A · 30 participantes junior).  
**Regla de oro:** nadie lee la diapositiva. El texto en pantalla tiene como máximo 30 palabras; ustedes comienzan mostrando **Ver Analogía**, reproducen o avanzan los pasos con el reproductor (`▶ Reproducir`, `Siguiente ▶`, `↺ Reiniciar`) y luego pulsan **Ver Técnico** para mapear la escena a las cabeceras HTTP reales. Cada slide integra en su pie la causalidad (**Por qué** + fuente verificable) y, con la tecla `N` (**Sustento**), abre la ficha completa *Qué / Cómo / Por qué* y defensa rápida.

---

## Reparto de tiempos y equipo

| Persona | Bloque horario | Duración | Slides | Foco principal |
| --- | --- | --- | --- | --- |
| **Persona 1** | 00:00 – 08:00 | 8 min | **1 – 5** | HTTP *stateless*, *stateful* vs. *stateless*, ciclo de vida de una cookie en vivo y atributos de seguridad. |
| **Persona 2** | 08:00 – 17:00 | 9 min | **6 – 10** | Por qué nacen los JWT, anatomía `Header.Payload.Signature`, `HS256` vs. `RS256`, almacenamiento y decisión. |
| **Persona 3** | 17:00 – 25:00 | 8 min | **11 – 16** | Simuladores *Vulnerable ↔ Protegido* (XSS, Fixation, CSRF, Cookie Poisoning), fallas JWT y pase al laboratorio. |

> **Tip en escena:** pulsen **Iniciar reloj** arriba a la derecha al arrancar la Persona 1. Atajos de teclado: `←/→` paso anterior/siguiente, `Espacio` reproducir/pausa, `R` reiniciar figura, `N` abrir panel de Sustento y Defensa, `Q` saltar a Anexos Q&A (A1–A5), `PgUp/PgDn` cambiar de slide.

---

## Bloque 1 · Persona 1 (00:00 – 08:00 · 8 minutos)

### Slide 1 — Portada · Persona 1 · ⏱ 0:45 (00:00 – 00:45)
**Clic/animación:** 0. al entrar, clic en **Iniciar** en el reloj | 1. clic en **▶ Reproducir** (o `Espacio`) para recorrer los 3 ejes de la charla (`Paso 1 de 3` → `Paso 3 de 3`).
**Texto en slide (palabras: 21):** *"Session Management: Cookies, JWT y ataques. Cómo recuerda la web quién eres, qué puede salir mal y cómo se defiende."*
**Analogía:** *"Tres paradas de la charla: pulsera con lista en recepción (cookie), pase sellado autónomo (JWT) e intento frenado en puerta (defensas)."*
**Qué observarás en el lab:** N/A (portada; mapa de los 3 bloques).
**Guion hablado:**
> "Hola a todos, bienvenidos. En veinticinco minutos vamos a ver cómo hace una web para recordar quién eres desde que inicias sesión hasta que alguien intenta robar ese acceso. Yo arranco con HTTP y cookies; [Nombre Persona 2] sigue con JWT; y [Nombre Persona 3] cierra con los ataques y defensas. *(Clic en ▶ Reproducir)* Aquí tienen el mapa completo en tres pasos: primero la cookie guardada en servidor, luego el pase firmado sin base central y finalmente cómo bloqueamos los ataques."

---

### Slide 2 — HTTP no recuerda a nadie · Persona 1 · ⏱ 1:30 (00:45 – 02:15)
**Clic/animación:** 0. entra en **Ver Analogía** + **Sin identificador (HTTP puro)**, `Paso 1 de 4` | 1. clic en **▶ Reproducir** (o avanzar `Paso 1 → 4`) para ver el `401` | 2. clic en **Ver Técnico** en `Paso 4` (`GET /perfil → 401 Unauthorized`) | 3. opcional (causa → efecto): cambiar variante a **Con identificador (Cookie)** para previsualizar el `200 OK` al viajar `Cookie: sid=9f8a`.
**Texto en slide (palabras: 21):** *"HTTP no recuerda a nadie. Cada petición empieza de cero. Sin un identificador, el servidor te trata como un desconocido."*
**Analogía:** *"Cliente con amnesia: saludas en la puerta, entras, y dos segundos después la recepción ya olvidó quién eres."*
**Qué observarás en el lab:** *"Repetirás /perfil sin cookie y verás el 401."*
**Guion hablado:**
> "Partamos del problema base. *(En Ver Analogía, ▶ Reproducir)* Imaginen que llegan a un evento, dicen su nombre con su clave y entran. Pero la recepción sufre de amnesia: apenas cierran el mostrador, ya no saben quién eres. Cuando vuelves a preguntar sin mostrar nada, te frenan: '¿quién eres?'. *(Clic en Ver Técnico, Paso 4)* En la web pasa exacto eso: `POST /login` responde `200 OK`, pero cuando pides `GET /perfil` sin identificador, recibes `401 Unauthorized`."

---

### Slide 3 — Dos formas de recordarte · Persona 1 · ⏱ 1:45 (02:15 – 04:00)
**Clic/animación:** 0. entra en **Ver Analogía** + **Stateful · cookie opaca**, recorrer `Paso 1 de 4` → `4 de 4` | 1. cambiar variante a **Stateless · token firmado** y recorrer `Paso 1 → 4` | 2. alternar a **Ver Técnico** en el paso 2/4 para enseñar `Set-Cookie: sid=9f8a7c` vs. `Authorization: Bearer`.
**Texto en slide (palabras: 20):** *"Dos formas de recordarte. Stateful guarda tus datos en el servidor; stateless los firma dentro de un token."*
**Analogía:** *"Stateful es el ticket de guardarropa con un número; Stateless es un pase VIP plastificado con tus datos y un sello oficial."*
**Qué observarás en el lab:** *"Inspeccionarás dónde vive el identificador: en el servidor o en el navegador."*
**Guion hablado:**
> "Para resolver esa amnesia hay dos caminos. *(Stateful en Ver Analogía)* El primero es **Stateful**: es como un guardarropa donde te dan un ticket con el número `9f8a`. Tus datos quedan adentro en el libro del servidor; si te tachan del libro, pierdes acceso al instante. *(Cambiar a Stateless)* El segundo es **Stateless**: aquí te dan un pase VIP con tus datos y un sello de agua oficial. *(Ver Técnico)* Cada puerta revisa la firma sin consultar una base de datos central."

---

### Slide 4 — Ciclo de vida de una cookie · Persona 1 · ⏱ 2:00 (04:00 – 06:00)
**Clic/animación:** 0. entra en **Ver Analogía** con `HttpOnly: ON`, `Secure: ON`, `SameSite=Lax`, `Petición=Mismo sitio · HTTPS` | 1. avanzar `Paso 1 → 3` | 2. cambiar a **Ver Técnico**, ir a `Paso 2` y apagar **`HttpOnly: OFF`** (se vuelve rojo), luego encenderlo (`ON`) | 3. ir a `Paso 3` y cambiar `Petición` a `Otro sitio · enlace (GET)` alternando `SameSite` entre **`Lax`** (enviada) y **`Strict`** (bloqueada), luego a `Otro sitio · POST` (bloqueo `SameSite=Lax`) y `Mismo sitio · HTTP` (bloqueo `Secure`).
**Texto en slide (palabras: 23):** *"Ciclo de vida de una cookie. El servidor la entrega una vez; el navegador la reenvía solo. Activa las banderas y observa."*
**Analogía:** *"Pulsera de evento: te la ponen una sola vez en la entrada y la muestras en cada puerta sin volver a identificarte."*
**Qué observarás en el lab:** *"Cambiarás banderas y verás cuándo el navegador envía o retiene la cookie."*
**Guion hablado:**
> "Veamos en vivo cómo viaja una cookie. *(Ver Analogía, Pasos 1→3)* En la entrada te ponen la pulsera con sus reglas; si un vendedor intenta leerla, está sellada; y en la puerta correcta la muestras sin pensarlo. *(Clic en Ver Técnico, Paso 2)* Ahora miren qué pasa si apago `HttpOnly`: al instante JavaScript lee `sid=9f8a7c` en rojo. Lo volvemos a activar. *(Paso 3)* Y miren la diferencia real en `SameSite`: si vienes de un enlace `GET` externo, `Lax` deja pasar la pulsera pero `Strict` la retiene; y si es un `POST` externo, ambos la frenan."

---

### Slide 5 — Atributos que blindan la cookie · Persona 1 · ⏱ 2:00 (06:00 – 08:00)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Sin el atributo**, `Atributo=HttpOnly` | 1. avanzar `Paso 1 → 3` y luego cambiar a **Con el atributo** para mostrar el escudo | 2. cambiar selector `Atributo` a `Secure`, `SameSite`, `Domain` o `Max-Age` según el ritmo, alternando **Ver Técnico** para ver la cabecera real.
**Texto en slide (palabras: 18):** *"Atributos que blindan la cookie. Elige un atributo y compara qué ataque ocurre con y sin él."*
**Analogía:** *"Cada bandera es una regla escrita en la pulsera: sellada para curiosos (HttpOnly), solo puertas con guardia (Secure), solo este evento (SameSite)."*
**Qué observarás en el lab:** *"Cambiarás un atributo a la vez y observarás qué ataque deja de funcionar."*
**Guion hablado:**
> "Aquí tienen las seis reglas que blindan una cookie. *(Mostrar HttpOnly Sin vs. Con)* Sin `HttpOnly`, un script se roba el número; con él, el vendedor ve la muñeca vacía. *(Cambiar a Secure / SameSite en Ver Técnico)* `Secure` exige HTTPS, `SameSite` frena peticiones desde otras webs, omitir `Domain` aísla subdominios, `Path` acota rutas y `Max-Age` le pone fecha de caducidad."
**Puente:** *"Ya vimos cómo nace y se blinda una cookie en un servidor. Pero ¿qué pasa cuando nuestra app crece y se divide en varias APIs independientes? Ahí entra [Nombre Persona 2] con JWT."*

---

## Bloque 2 · Persona 2 (08:00 – 17:00 · 9 minutos)

### Slide 6 — ¿Por qué existen los JWT? · Persona 2 · ⏱ 1:30 (08:00 – 09:30)
**Clic/animación:** 0. entra en **Ver Analogía** + **Flujo normal** | 1. clic en **▶ Reproducir** (`Paso 1 de 4` → `4 de 4`) | 2. cambiar variante a **Auth Server caído** (`Paso 1 → 3`) para demostrar causa → efecto: API Pedidos valida el token ya emitido sin contactar al emisor | 3. clic en **Ver Técnico** (`Authorization: Bearer` y `verify(token, jwksCache)`).
**Texto en slide (palabras: 21):** *"¿Por qué existen los JWT? Un pase firmado que cada API verifica por su cuenta, sin consultar una base central."*
**Analogía:** *"Pase VIP con sello de agua: la taquilla lo sella una vez y el guardia de cada sala comprueba el sello sin llamar por teléfono a nadie."*
**Qué observarás en el lab:** *"Leerás un JWT real y verás que cada API lo verifica por su cuenta."*
**Guion hablado:**
> "Gracias [Nombre Persona 1]. Imaginen varias APIs separadas: Pedidos, Pagos, Catálogo. Si todas consultan al mismo Redis en cada clic, se forma un cuello de botella. *(Ver Analogía, ▶ Reproducir)* Con un JWT, la taquilla te da un pase VIP con sello de agua y cada guardia de sala revisa ese sello por su cuenta. *(Clic en Ver Técnico)* En HTTP eso viaja en la cabecera `Authorization: Bearer` y cada API valida la firma localmente."

---

### Slide 7 — Header . Payload . Signature · Persona 2 · ⏱ 2:15 (09:30 – 11:45)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Vulnerable**, `Paso 1 de 3` | 1. avanzar `Paso 2` (`alg: none`) y `Paso 3` (aceptado en rojo) | 2. cambiar variante a **Protegido** (`Paso 1 → 3`) y luego pasar a **Ver Técnico** editando el campo `role que escribe el atacante` (ej. `superadmin`) para ver la firma HMAC romperse en rojo en vivo.
**Texto en slide (palabras: 19):** *"Header . Payload . Signature. Base64URL no cifra: cualquiera lee el payload. Solo la firma delata cambios."*
**Analogía:** *"Sobre transparente con sello de agua: cualquiera puede leer qué dice el pase por dentro, pero si cambian una letra, el sello deja de cuadrar."*
**Qué observarás en el lab:** *"Editarás el payload de un token y verás cómo el servidor lo rechaza."*
**Guion hablado:**
> "Abramos un JWT por dentro. *(Ver Analogía, Paso 1)* Tiene tres partes: etiqueta, datos y sello de agua. Primer mito importante: esos datos están en **Base64URL**, no cifrados; cualquiera los lee como un sobre transparente, así que nunca guarden contraseñas ahí. *(Cambiar a Protegido + Paso 2 y 3, luego Ver Técnico)* Miren en vivo: si el atacante cambia `role` a `admin`, la firma esperada ya no coincide y el servidor lo rechaza. Solo pasaría en la variante **Vulnerable** si el backend cometiera el error de aceptar `alg: none` sin firma."

---

### Slide 8 — HS256 vs. RS256 · Persona 2 · ⏱ 1:45 (11:45 – 13:30)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **HS256 · secreto compartido**, avanzar `Paso 1 → 3` (muestra cómo al caer un guardia fabrica pases) | 1. cambiar variante a **RS256 · privada + pública**, avanzar `Paso 1 → 3` | 2. alternar a **Ver Técnico** en el `Paso 3` (`sign() requiere la llave privada`).
**Texto en slide (palabras: 19):** *"HS256 vs. RS256. Un secreto compartido firma y verifica; con RS256 solo el emisor puede firmar."*
**Analogía:** *"HS256 da copias de la llave maestra a todos los guardias; RS256 reparte solo un molde para revisar el sello, no para fabricarlo."*
**Qué observarás en el lab:** *"Compararás qué puede hacer una API comprometida con cada tipo de llave."*
**Guion hablado:**
> "¿Y con qué llave firmamos? *(HS256 en Ver Analogía, Pasos 1→3)* Con **HS256**, la oficina y cada guardia comparten exactamente la misma llave secreta. Si un intruso compromete a un solo guardia, se lleva la llave y puede fabricar pases de admin perfectos. *(Cambiar a RS256, Pasos 1→3 + Ver Técnico)* Con **RS256**, el Auth Server guarda la llave privada para firmar y reparte solo la llave pública (JWKS). Si cae una API, solo puede verificar, jamás emitir tokens nuevos."

---

### Slide 9 — ¿Dónde guardar el JWT? · Persona 2 · ⏱ 1:45 (13:30 – 15:15)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **localStorage** | **[Interacción con audiencia — 15 seg]**: *"Levanten la mano quienes hayan visto guardar el JWT en localStorage."* | 1. avanzar `Paso 1 → 3` (carterista roba el pase del bolsillo) | 2. cambiar variante a **Cookie HttpOnly** y avanzar `Paso 1 → 3` | 3. pulsar **Ver Técnico** en `Paso 2` (`document.cookie → ""`).
**Texto en slide (palabras: 21):** *"¿Dónde guardar el JWT? localStorage lo lee cualquier script; una cookie HttpOnly no, pero pide defensa CSRF."*
**Analogía:** *"Bolsillo abierto del abrigo (`localStorage`) frente a cajita sellada (`Cookie HttpOnly`) que el código de la página no puede abrir."*
**Qué observarás en el lab:** *"Intentarás leer el token desde la consola y verás qué almacenamiento lo expone."*
**Guion hablado:**
> "Pregunta rápida antes de tocar nada: levanten la mano quienes hayan visto un tutorial que guarda el JWT en `localStorage`. *(Pausa breve)* Es súper común, pero miren lo que pasa. *(Ver Analogía en localStorage, Pasos 1→3)* Es como llevar el pase en un bolsillo abierto: si se cuela un script malicioso (XSS), mete la mano y se lleva el token completo. *(Cambiar a Cookie HttpOnly + Ver Técnico)* En cambio, dentro de una cookie `HttpOnly`, JavaScript ve la cajita cerrada; solo recuerda combinarla con `SameSite` contra CSRF."

---

### Slide 10 — Cookie opaca o JWT · Persona 2 · ⏱ 1:45 (15:15 – 17:00)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Caso A · app web / banca**, avanzar `Paso 1 → 3` | 1. cambiar variante a **Caso B · APIs / SSO**, avanzar `Paso 1 → 3` | 2. pulsar **Ver Técnico** para mostrar `redis.del` vs. `exp: +10 min`.
**Texto en slide (palabras: 20):** *"Cookie opaca o JWT. Revocar al instante pide cookie opaca; APIs desacopladas piden JWT de vida corta."*
**Analogía:** *"Tachar el ticket del libro y anularlo al instante frente a un pase con hora de vencimiento corta que no consulta ningún libro."*
**Qué observarás en el lab:** *"Compararás cerrar sesión con cookie opaca frente a un JWT aún vigente."*
**Guion hablado:**
> "Entonces, ¿cuál elegir? No es una pelea de bandos. *(Caso A, Pasos 1→3)* En una app web o bancaria, si necesitas cerrar sesión al segundo o bloquear una cuenta comprometida, gana la **cookie opaca stateful**: borras la fila en Redis y el ticket viejo muere en el acto. *(Caso B + Ver Técnico)* Si tienes APIs distribuidas o SSO, usa **JWT** con expiración corta de diez minutos y rotación de *refresh tokens*."
**Puente:** *"Hasta aquí vimos cómo se diseñan cookies y JWT cuando todo está bien puesto. Ahora [Nombre Persona 3] nos muestra qué pasa en vivo cuando falta una de estas piezas."*

---

## Bloque 3 · Persona 3 (17:00 – 25:00 · 8 minutos)

### Slide 11 — Robo de cookie con XSS · Persona 3 · ⏱ 1:30 (17:00 – 18:30)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Vulnerable**, clic en **▶ Reproducir** (`Paso 1 de 4` → `4 de 4`) | 1. cambiar variante a **Protegido** (se reinicia a `Paso 1 de 4`), clic en **▶ Reproducir** | 2. pulsar **Ver Técnico** en `Paso 3` (`document.cookie = ""` bloqueado con escudo `HttpOnly activo`).
**Texto en slide (palabras: 18):** *"Robo de cookie con XSS. Sin HttpOnly, un script inyectado lee document.cookie y exfiltra la sesión fuera del navegador."*
**Analogía:** *"Pulsera a la vista que un vendedor ambulante copia, frente a pulsera sellada que no puede leer."*
**Qué observarás en el lab:** *"Verás document.cookie vacío al activar HttpOnly en la cookie de sesión."*
**Guion hablado:**
> "Gracias [Nombre Persona 2]. Vamos a ver los cuatro ataques clásicos con el reproductor. *(Vulnerable en Ver Analogía, ▶ Reproducir)* Primero, robo por XSS: sin `HttpOnly`, te dan la pulsera sin sellar; cuando un script malicioso se cuela en la página, lee `document.cookie` y el intruso se lleva tu sesión a otra máquina. *(Cambiar a Protegido + Ver Técnico, Paso 3)* Al activar `HttpOnly`, el script sigue corriendo pero `document.cookie` le devuelve vacío: el escudo corta el robo persistente."

---

### Slide 12 — Session Fixation · Persona 3 · ⏱ 1:30 (18:30 – 20:00)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Vulnerable**, avanzar `Paso 1 → 4` | 1. cambiar variante a **Protegido**, avanzar `Paso 1 → 4` | 2. pulsar **Ver Técnico** en `Paso 3` (`delete store['FIX9']` + `Set-Cookie: sid=NEW8`).
**Texto en slide (palabras: 21):** *"Session Fixation. El atacante fija un ID conocido; si el servidor no lo regenera al entrar, lo hereda."*
**Analogía:** *"Darle a alguien una pulsera ya anotada por el atacante antes de que entre al evento."*
**Qué observarás en el lab:** *"Verás si el ID de sesión cambia o no después de iniciar sesión."*
**Guion hablado:**
> "Segundo ataque: *Session Fixation*. *(Vulnerable en Ver Analogía, Pasos 1→4)* Aquí el intruso actúa antes del login: te entrega una pulsera cuyo número `FIX9` ya anotó. Tú inicias sesión con tu clave, pero si el servidor comete el error de mantener el mismo número, el intruso muestra `FIX9` y entra como tú. *(Cambiar a Protegido + Ver Técnico)* La defensa es simple: al iniciar sesión, el backend destruye `FIX9` y te entrega una pulsera nueva (`NEW8`). El número viejo queda muerto."

---

### Slide 13 — CSRF: petición forjada · Persona 3 · ⏱ 1:30 (20:00 – 21:30)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Vulnerable**, avanzar a `Paso 2` | **[Interacción con audiencia — 15 seg]**: *"Si Ana abre esa página trampa, ¿el navegador envía su pulsera sola?"* | 1. avanzar `Paso 3 → 4` (`200 OK · transferido`) | 2. cambiar variante a **Protegido**, avanzar `Paso 1 → 4` y mostrar **Ver Técnico** en `Paso 3` (`SameSite activo`) y `Paso 4` (`403 · falta token CSRF`).
**Texto en slide (palabras: 18):** *"CSRF: petición forjada. Otro sitio provoca una petición y el navegador adjunta tu cookie sin preguntar."*
**Analogía:** *"Engañar a quien ya trae la pulsera puesta para que firme un pedido sin darse cuenta."*
**Qué observarás en el lab:** *"Enviarás un POST desde otro sitio y verás si viaja la cookie."*
**Guion hablado:**
> "Tercer ataque: CSRF. *(Vulnerable en Ver Analogía, Paso 2)* Ana ya tiene su pulsera puesta, y entra a un sitio trampa que le pide firmar un pedido oculto. Pregunta rápida para todos: aunque el pedido salga de otra pestaña, ¿el navegador adjunta la cookie? *(Pausa breve → Pasos 3 y 4)* ¡Sí! Porque el navegador solo mira el destino y manda la pulsera sin preguntar. *(Cambiar a Protegido + Ver Técnico)* Con `SameSite=Lax` el navegador retiene la cookie en peticiones externas, y el token anti-CSRF en el servidor frena cualquier intento con `403`."

---

### Slide 14 — Cookie Poisoning · Persona 3 · ⏱ 1:15 (21:30 – 22:45)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Vulnerable**, avanzar `Paso 1 → 4` (`role=user` → `role=admin` → `200 OK`) | 1. cambiar variante a **Protegido**, avanzar `Paso 1 → 4` y pulsar **Ver Técnico** en `Paso 3` (`Estado en servidor`).
**Texto en slide (palabras: 17):** *"Cookie Poisoning. Si el rol vive en una cookie editable, cualquiera puede ascender a admin."*
**Analogía:** *"Un boleto con tu categoría escrita a mano: el intruso tacha 'normal' con marcador, escribe 'VIP' y pasa."*
**Qué observarás en el lab:** *"Editarás una cookie en DevTools y verás si el servidor la cree."*
**Guion hablado:**
> "Cuarto ataque: *Cookie Poisoning*. *(Vulnerable en Ver Analogía, Pasos 1→4)* Si guardas `role=user` directo en una cookie legible y sin firma, cualquiera abre DevTools, cambia `user` por `admin` y entra al panel. *(Cambiar a Protegido + Ver Técnico)* La regla es tajante: el boleto solo lleva un número opaco (`sid`), o bien va firmado con HMAC; la lista de quién es admin siempre vive en el servidor."

---

### Slide 15 — Fallas de JWT · Persona 3 · ⏱ 1:30 (22:45 – 24:15)
**Clic/animación:** 0. entra en **Ver Analogía**, variante **Vulnerable**, `Falla=alg: none`, avanzar `Paso 1 → 3` | 1. cambiar variante a **Protegido** y pulsar **Ver Técnico** en `Paso 2` (`Whitelist de alg`) | 2. mostrar rápidamente en el selector `Falla` los casos `Confusión RS256→HS256`, `Secreto débil` y `Sin exp` en modo **Protegido**.
**Texto en slide (palabras: 21):** *"Fallas de JWT. Acepta alg: none, secretos débiles o tokens eternos y el sello deja de proteger."*
**Analogía:** *"Cuatro formas de burlar un sello: borrarlo (`alg: none`), usar el molde público como tinta secreta (`RS256→HS256`), adivinar la tinta (`secreto débil`) o quitarle fecha límite (`sin exp`)."*
**Qué observarás en el lab:** *"Enviarás tokens manipulados y observarás qué validaciones los frenan."*
**Guion hablado:**
> "Para cerrar los vectores, cuatro errores críticos en JWT. *(Vulnerable con alg: none)* Si aceptan `alg: none`, el intruso borra el sello; si mezclan `RS256` con `HS256`, usa la clave pública como secreto; con un secreto débil lo adivina offline; y sin `exp` el pase nunca vence. *(Protegido + Ver Técnico)* Solución: lista blanca fija de algoritmos en servidor, secretos de alta entropía o `RS256` estricto, y expiración corta."

---

### Slide 16 — Cierre y pase al laboratorio · Persona 3 · ⏱ 0:45 (24:15 – 25:00)
**Clic/animación:** 0. dejar proyectada la lámina de cierre con las 4 reglas de oro y la leyenda de colores. Detener el reloj superior (`Pausar reloj`).
**Texto en slide (palabras: 18):** *"Ahora pasamos al laboratorio práctico. Reglas de oro: Regenera el ID · Banderas de cookie · Estado en servidor · JWT estricto."*
**Analogía:** *"Con el mapa de colores y las cuatro reglas en mente, ya saben qué mirar en cada puerta."*
**Qué observarás en el lab:** N/A (diapositiva de cierre y transición).
**Guion hablado:**
> "Quédense con estas cuatro reglas de oro: regeneren siempre el ID al iniciar sesión, blinden sus cookies con `HttpOnly`, `Secure` y `SameSite`, dejen la autoridad en el servidor y validen algoritmo y expiración en cada JWT.
> Muchas gracias por acompañarnos en estos veinticinco minutos. **Ahora pasamos al laboratorio práctico.**"

---

## Especificación de ejemplos interactivos (Qué, Cómo y Por qué)

| Slide / Anexo | Variables de entrada | Caso base | Caso extremo | Conclusión observable (Qué, Cómo y Por qué) |
| --- | --- | --- | --- | --- |
| **Slide 1** | Selector de paso (`1..3`) | Paso 1 (`Cookie opaca`) | Paso 3 (`Ataque bloqueado`) | **Qué:** mapa de la charla. **Cómo:** recorre los 3 bloques reales. **Por qué:** anticipa la relación entre estado, verificación y defensa. |
| **Slide 2** | `Identificador`, `Modo`, `Paso` | `Sin identificador` (`401`) | `Con identificador` (`Set-Cookie` → `200 OK`) | **Qué:** HTTP stateless. **Cómo:** `GET /perfil` falla sin credencial y pasa con cookie. **Por qué:** `RFC 9110` no conserva estado entre peticiones. |
| **Slide 3** | `Arquitectura`, `Modo`, `Paso` | `Stateful` (consulta Redis) | `Stateless` (firma local sin DB) | **Qué:** ubicación del estado. **Cómo:** Redis vs. verificación local. **Por qué:** define revocación instantánea vs. escala distribuida. |
| **Slide 4** | `HttpOnly`, `Secure`, `SameSite`, `Petición (4)` | `HttpOnly=ON`, `Secure=ON`, `Lax`, `HTTPS` | `SameSite=None` + `Secure=OFF` (rechazada) o `GET` externo (`Strict` vs `Lax`) | **Qué:** políticas de cookie. **Cómo:** navegador expone/retiene cookie según banderas. **Por qué:** `RFC 6265 / draft rfc6265bis` aplica controles antes de enviar o exponer a JS. |
| **Slide 5** | `Estado (Sin/Con)`, `Atributo (6)` | `Con atributo` (bloqueo) | `Sin atributo` (explotación directa) o `Max-Age` editado | **Qué:** 6 banderas de blindaje. **Cómo:** compara ataque con y sin cada bandera. **Por qué:** cada atributo cierra una superficie distinta; expiración real requiere validación en servidor. |
| **Slide 6** | `Disponibilidad Auth Server`, `Paso` | `Flujo normal` | `Auth Server caído (503)` | **Qué:** verificación desacoplada. **Cómo:** API Pedidos valida con JWKS en caché aunque Auth caiga. **Por qué:** firma asimétrica evita punto único de consulta (`RFC 7519`). |
| **Slide 7** | `Variante`, `role` editable, `Paso` | `role=user` con firma válida | `role=admin` (`401` vs. `alg: none` aceptado) | **Qué:** anatomía JWS. **Cómo:** cambia Base64URL en vivo y rompe HMAC. **Por qué:** Base64URL codifica, solo la firma valida integridad (`RFC 7515`). |
| **Slide 8** | `Algoritmo (HS256/RS256)`, `Paso` | `RS256` (API comprometida solo verifica) | `HS256` (API comprometida forja `admin`) | **Qué:** simétrico vs. asimétrico. **Cómo:** extracción de clave en API externa. **Por qué:** separar firma y verificación aplica mínimo privilegio (`RFC 7518`). |
| **Slide 9** | `Almacenamiento`, `Paso` | `Cookie HttpOnly` (`document.cookie=""`) | `localStorage` (exfiltración por XSS) | **Qué:** almacenamiento en navegador. **Cómo:** lectura desde JS inyectado. **Por qué:** DOM accede a `localStorage`, no a `HttpOnly` (`OWASP`). |
| **Slide 10** | `Escenario (Banca vs. APIs)`, `Paso` | `Caso A`: `redis.del` → `401` inmediato | `Caso B`: JWT robado sigue válido hasta `exp` | **Qué:** criterio de decisión. **Cómo:** compara logout real vs. expiración. **Por qué:** sin estado en servidor no hay revocación instantánea trivial. |
| **Slides 11–14** | `Vulnerable ↔ Protegido`, `Modo`, `Paso` | `Protegido` (escudo activo) | `Vulnerable` (robo XSS, Fixation, CSRF, Poisoning) | **Qué:** 4 ataques clásicos. **Cómo:** secuencia paso a paso y bloqueo. **Por qué:** demuestra la causa raíz y el control específico en cada vector. |
| **Slide 15** | `Vulnerable ↔ Protegido`, `Falla (4)` | `Protegido` (whitelist, entropía, `exp`) | `alg: none`, `RS256→HS256`, secreto débil o sin `exp` | **Qué:** errores de validación JWT. **Cómo:** falsificación vs. rechazo estricto. **Por qué:** el servidor debe imponer reglas sin confiar en el cliente (`RFC 8725`). |
| **Anexo A1** | `Escenario CSRF (3)` | `POST cross-site` (bloqueado) | `GET` mutante o subdominio comprometido (cookie enviada) | **Qué:** límites de `SameSite=Lax`. **Cómo:** compara cuándo viaja la cookie. **Por qué:** `same-site ≠ same-origin` y GET top-level envía cookies. |
| **Anexo A2** | `Estrategia (4)`, `TTL (1..60 min)` | `Cookie opaca` (`0 s`, 1 DB) | `JWT puro` (`TTL` abierto) vs. `Access + Refresh rotado` | **Qué:** revocación vs. consultas. **Cómo:** recalcula ventana máxima y lecturas DB. **Por qué:** acotar abuso exige TTL corto + refresh rotado o estado. |
| **Anexo A3** | `Vector XSS (3)` | `Exfiltración` (bloqueada por `HttpOnly`) | `Acción in-session` (`fetch()` autenticado) | **Qué:** alcance real de `HttpOnly`. **Cómo:** compara lectura DOM vs. `fetch()`. **Por qué:** `HttpOnly` no frena XSS activo; exige escape + CSP. |
| **Anexo A4** | `Filtro de prioridad (3)` | `Todas` | `Prioridad: revocación` vs. `APIs distribuidas` | **Qué:** matriz arquitectónica. **Cómo:** resalta opciones óptimas y RFCs. **Por qué:** separa estándares verificables de decisiones contextuales. |
| **Anexo A5** | `Filtro por tema (4)` + salto directo | `Todas (6)` | Selección por categoría (`Cookies`, `JWT`, `Arquitectura`) | **Qué:** índice de Q&A. **Cómo:** vincula cada objeción a su simulación. **Por qué:** permite defender preguntas difíciles con evidencia en vivo. |

---

## Tabla de respaldo Q&A (Posibles preguntas del público → Respuesta clave + Slide de respaldo)

Pulsen **`Q`** (o **Anexos Q&A (5)**) para abrir las diapositivas de respaldo `A1–A5`, o **`N`** en cualquier slide para ver su ficha *Qué / Cómo / Por qué*.

| Posible pregunta del público | Respuesta clave | Slide / Anexo de respaldo |
| --- | --- | --- |
| **¿`SameSite=Lax` elimina por completo CSRF?** | No: permite cookies en navegación top-level `GET` y trata a todos los subdominios (`eTLD+1`) como *same-site*. Mantén token anti-CSRF, `__Host-` y `GET` sin mutaciones (`draft rfc6265bis`). | **Anexo A1** |
| **¿Cuándo es legítimo usar `SameSite=None`?** | Solo en integraciones cross-site necesarias (p. ej. embeds o flujos OAuth entre dominios distintos), siempre con `Secure` obligatorio y defensa anti-CSRF explícita. | **Slide 4** |
| **¿Cómo revocar un JWT tras robo o renovarlo cada 10 minutos?** | Un JWT puro no se invalida antes de `exp`; usa cookie opaca (`0 s`), *denylist* de `jti` en Redis, o *access token* corto (`5–15 min`) + *refresh token* rotado en servidor (`RFC 8725`). | **Anexo A2** / **Slide 10** |
| **¿Activar `HttpOnly` protege contra ataques XSS?** | Solo bloquea el robo persistente de la cookie (`document.cookie` vacío); un script XSS aún puede ejecutar `fetch()` autenticado en la sesión abierta. La mitigación raíz es escape contextual + CSP. | **Anexo A3** / **Slide 11** |
| **¿Qué ocurre si un backend `RS256` acepta `HS256`?** | Se produce confusión de algoritmo: el atacante usa la clave pública RSA (conocida) como secreto HMAC para firmar tokens válidos. El servidor debe fijar lista blanca de algoritmos (`RFC 8725`). | **Slide 15** |
| **¿Por qué no cifrar los datos del JWT en vez de solo firmarlos?** | El JWT estándar web es **JWS** (`RFC 7515`: integridad, no confidencialidad). Si se requiere cifrado existe **JWE** (`RFC 7516`), pero basta con evitar secretos en los *claims*. | **Slide 7** |
| **¿Conviene cookie opaca o JWT (incluidas apps móviles)?** | App web clásica: cookie opaca (`__Host-`, `HttpOnly`, `Secure`, `SameSite=Lax`) para revocación inmediata. APIs distribuidas o móvil nativo: JWT corto en `Bearer` + *refresh* seguro. | **Anexo A4** / **Anexo A5** |
| **¿Cuál es el valor por defecto de `SameSite` si se omite?** | Navegadores modernos basados en Chromium aplicaron `Lax` por defecto (con excepción temporal previa de 2 min para `POST` `[verificar vigencia]`); decláralo siempre explícitamente. | **Slide 4** / **Anexo A1** |
