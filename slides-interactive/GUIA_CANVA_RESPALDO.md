# Guía de Respaldo Estático (Canva / PowerPoint) — 16 Diapositivas + 5 Anexos Q&A

Respaldo visual estático sincronizado 1:1 con [index.html](index.html) para proyectar si falla el navegador o no hay acceso local a la web interactiva.

## Paleta funcional y estética editorial sobria

| Rol en diagramas | Hexadecimal | Uso visual |
| --- | --- | --- |
| Navegador / Cliente | `#2563EB` / `#DBEAFE` | Cajas de navegador/visitante y flechas de cliente |
| Servidor / Backend | `#047857` / `#D1FAE5` | Recepción, servidores, Redis, APIs y tarjetas claras de código HTTP |
| Cookie / Sesión / Token válido | `#0D9488` / `#CCFBF1` | Pulseras, pases VIP, cookies emitidas y flujos válidos |
| Atacante / Riesgo / Vulnerabilidad | `#F0605D` / `#FEE2E2` | Intrusos, firmas rotas y respuestas comprometidas |
| Defensa activa / Bloqueo | `#0EA5A4` / `#CFFAFE` | Escudo + `✕` sobre la flecha y badge claro (*HttpOnly activo*, *SameSite activo*) |

**Reglas de diseño:** Fondo claro `#FAFAF7`, tarjetas blancas con línea fina de `1 px` (sin sombras pesadas ni marcos dobles), tipografía sans (`≥ 24 pt` proyectado, `tabular-nums` en métricas y tablas) y monoespaciada para cabeceras HTTP en tarjetas claras (sin consolas negras, sin emojis decorativos ni degradados de IA). Máximo 30 palabras de texto base por lámina principal, más 1 línea de **Por qué** (con etiqueta de sustento) y 1 línea de puente al laboratorio.

---

## Mapa de 16 Diapositivas (25 minutos · 3 Expositores)

| Slide | Tiempo | Exp. | Título y texto base (≤ 30 palabras) | Analogía visual y puente al lab |
| --- | --- | --- | --- | --- |
| **1** | 00:00–00:45 | E1 | **Session Management: Cookies, JWT y ataques.** Cómo recuerda la web quién eres, qué puede salir mal y cómo se defiende. | Síntesis de los 3 ejes en escena: cookie stateful (`sid`), JWT stateless (`Bearer`) y bloqueo de ataques. |
| **2** | 00:45–02:15 | E1 | **HTTP no recuerda a nadie.** Cada petición empieza de cero. Sin un identificador, el servidor te trata como un desconocido. | *Cliente con amnesia* → `POST /login` (`200 OK`) y `GET /perfil` (`401`). **Lab:** Repetirás `/perfil` sin cookie y verás el 401. |
| **3** | 02:15–04:00 | E1 | **Dos formas de recordarte.** Stateful guarda tus datos en el servidor; stateless los firma dentro de un token. | *Ticket de guardarropa* (`sid=9f8a` en libro/Redis) vs. *Pase VIP con sello* (JWT). **Lab:** Verás dónde vive el identificador. |
| **4** | 04:00–06:00 | E1 | **Ciclo de vida de una cookie.** El servidor la entrega una vez; el navegador la reenvía solo. Activa las banderas y observa. | *Pulsera de evento* entregada una vez y revisada en cada puerta. **Lab:** Cambiarás banderas y verás cuándo viaja la cookie. |
| **5** | 06:00–08:00 | E1 | **Atributos que blindan la cookie.** Elige un atributo y compara qué ataque ocurre con y sin él. | Reglas escritas en la pulsera (`HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`, `Max-Age`). **Lab:** Verás qué ataque frena cada uno. |
| **6** | 08:00–09:30 | E2 | **¿Por qué existen los JWT?** Un pase firmado que cada API verifica por su cuenta, sin consultar una base central. | *Pase VIP con sello de agua*: la taquilla lo sella una vez y cada guardia lo valida local. **Lab:** Verás un JWT verificado localmente. |
| **7** | 09:30–11:45 | E2 | **Header . Payload . Signature.** Base64URL no cifra: cualquiera lee el payload. Solo la firma delata cambios. | *Sobre transparente con sello*: todos leen los datos; editar `role` rompe el sello (`401`), salvo con `alg: none`. **Lab:** Editarás un payload. |
| **8** | 11:45–13:30 | E2 | **HS256 vs. RS256.** Un secreto compartido firma y verifica; con RS256 solo el emisor puede firmar. | *Llave maestra compartida* vs. *molde público* (solo verifica). **Lab:** Compararás qué logra una API caída en cada esquema. |
| **9** | 13:30–15:15 | E2 | **¿Dónde guardar el JWT?** localStorage lo lee cualquier script; una cookie HttpOnly no, pero pide defensa CSRF. | *Bolsillo abierto del abrigo* (XSS lo vacía) vs. *cajita sellada* (`HttpOnly`). **Lab:** Leerás el token desde consola para comprobar exposición. |
| **10** | 15:15–17:00 | E2 | **Cookie opaca o JWT.** Revocar al instante pide cookie opaca; APIs desacopladas piden JWT de vida corta. | *Tachar el ticket del libro* (`redis.del`) vs. *pase con hora límite* (`exp: +10 min`). **Lab:** Compararás logout con cookie vs. JWT. |
| **11** | 17:00–18:30 | E3 | **Robo de cookie con XSS.** Sin HttpOnly, un script inyectado lee document.cookie y exfiltra la sesión fuera del navegador. | *Vendedor copia pulsera sin sello* vs. *pulsera sellada* (`document.cookie = ""`). **Lab:** Verás `document.cookie` vacío con `HttpOnly`. |
| **12** | 18:30–20:00 | E3 | **Session Fixation.** El atacante fija un ID conocido; si el servidor no lo regenera al entrar, lo hereda. | *Darle a alguien una pulsera ya anotada* (`FIX9`) vs. *romper la vieja y dar `NEW8`*. **Lab:** Verás si el ID cambia tras el login. |
| **13** | 20:00–21:30 | E3 | **CSRF: petición forjada.** Otro sitio provoca una petición y el navegador adjunta tu cookie sin preguntar. | *Engañar a quien ya trae la pulsera puesta para firmar un pedido* vs. `SameSite=Lax` + token CSRF. **Lab:** POST externo con/sin cookie. |
| **14** | 21:30–22:45 | E3 | **Cookie Poisoning.** Si el rol vive en una cookie editable, cualquiera puede ascender a admin. | *Boleto con categoría escrita a mano* (tachado a `VIP`) vs. *número opaco en lista del portero*. **Lab:** Editarás una cookie en DevTools. |
| **15** | 22:45–24:15 | E3 | **Fallas de JWT.** Acepta alg: none, secretos débiles o tokens eternos y el sello deja de proteger. | *Sello borrado* (`alg: none`), *molde usado como tinta* (`RS256→HS256`), *tinta adivinable* (`secreto débil`) y *pase sin fecha* (`sin exp`) vs. validación estricta. **Lab:** Tokens manipulados. |
| **16** | 24:15–25:00 | E3 | **Ahora pasamos al laboratorio práctico.** Reglas de oro: Regenera el ID · Banderas de cookie · Estado en servidor · JWT estricto. | Fondo claro con borde teal, las 4 reglas de oro, síntesis OWASP y leyenda completa de 5 colores funcionales. |

---

## Anexos de Respaldo — Ronda de Preguntas y Defensa (A1–A5)

Proyectar solo si surge la pregunta en la ronda de Q&A (acceso en vivo con tecla `Q` o botón **Anexos Q&A (5)**).

| Anexo | Pregunta / Objeción | Qué muestra la lámina de respaldo | Sustento verificable |
| --- | --- | --- | --- |
| **A1** | **¿SameSite=Lax elimina por completo CSRF?** | Compara `POST cross-site` (bloqueado) vs. `GET` top-level con mutación (cookie adjunta) vs. subdominio comprometido (`same-site ≠ same-origin`). | `Hecho · RFC 9110 / draft rfc6265bis`; excepción 2 min en Chromium sin `SameSite` explícito `[verificar]`. |
| **A2** | **¿Cómo revocar un JWT vs. sesión stateful?** | Métricas de ventana máxima de abuso (`TTL` vs. `0 s`) y consultas al almacén (`0` vs. `1`) comparando JWT puro, Access + Refresh rotado, JWT + Denylist y Cookie opaca. | `Modelo` + `Hecho · RFC 8725` (access token corto + refresh rotado/revocable). |
| **A3** | **¿HttpOnly protege contra ataques XSS?** | Contrasta exfiltración de cookie (mitigada) vs. `fetch()` autenticado desde pestaña víctima (no bloqueado) vs. defensa raíz (escape + CSP). | `Hecho · Modelo Same-Origin / OWASP XSS Prevention`. |
| **A4** | **Matriz de decisión y estándares** | Tabla comparativa de 4 arquitecturas (`Cookie opaca`, `JWT Cookie HttpOnly`, `JWT Memoria + Refresh`, `JWT localStorage`) + lista de RFCs. | `Hecho · RFC 9110, 6265 / draft rfc6265bis, 7519, 7515, 7518, 8725, OWASP` vs. `Interpretación` (criterio por contexto). |
| **A5** | **Preguntas frecuentes y slides de respaldo** | Tabla índice con las 6 preguntas más probables del público, su respuesta clave y acceso directo a la slide o anexo correspondiente. | `Guía Q&A` enlazada a los simuladores y RFCs citados. |
