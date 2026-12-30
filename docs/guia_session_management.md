# Guía Técnica de Referencia: Session Management (Cookies, JWT) & Cookie Attacks

> **Material de apoyo teórico · Exposición técnica (25 minutos · 30 participantes)**  
> Documento estructurado con jerarquía limpia de títulos, bloques HTTP y tablas Markdown estándar para exportar directamente a Word (`.docx`) mediante Pandoc (`pandoc docs/guia_session_management.md -o docs/guia_session_management.docx`) o importación directa.

---

## 1. Fundamentos: HTTP Stateless vs. Sesiones Stateful

El protocolo HTTP es **sin estado (*stateless*)** por diseño: cada par petición-respuesta es completamente independiente y no conserva memoria de llamadas anteriores. Cuando un usuario envía sus credenciales en `POST /login` y recibe `200 OK`, el protocolo olvida esa autenticación en la siguiente petición (`GET /perfil`), devolviendo `401 Unauthorized` a menos que el cliente adjunte un comprobante de sesión en cada llamada.

Para resolver esta amnesia sin pedir contraseña en cada clic, existen dos modelos arquitectónicos principales.

### 1.1 Modelo Stateful (Identificador Opaco en Servidor)

Tras validar las credenciales del usuario, el servidor crea un registro en un almacén centralizado (Redis, memoria compartida o base de datos) y entrega al navegador únicamente un **identificador opaco** (`Session ID`) generado con un generador criptográficamente seguro (CSPRNG, mínimo 128 bits de entropía).

**Ejemplo de intercambio HTTP (Stateful):**

```http
POST /login HTTP/1.1
Host: app.ejemplo.local
Content-Type: application/json

{"user": "ana@ejemplo.local", "password": "••••••••"}
```

```http
HTTP/1.1 200 OK
Set-Cookie: __Host-sid=9f8a7c6b5e4d3a21f0c4b891; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
Content-Type: application/json

{"status": "authenticated"}
```

En llamadas posteriores, el navegador adjunta automáticamente la cabecera `Cookie`:

```http
GET /perfil HTTP/1.1
Host: app.ejemplo.local
Cookie: __Host-sid=9f8a7c6b5e4d3a21f0c4b891
```

- **Ventaja clave:** revocación inmediata y centralizada; borrar el registro en Redis invalida la sesión al instante.
- **Costo operativo:** exige consultar el almacén de sesiones en cada petición autenticada o replicar el estado entre instancias.

### 1.2 Modelo Stateless (Tokens Autocontenidos)

En el modelo *stateless*, el servidor empaqueta la identidad y permisos mínimos del usuario dentro de un token firmado criptográficamente (habitualmente un **JSON Web Token** o JWT) y lo entrega al cliente. En peticiones posteriores, cualquier servicio verifica la firma localmente sin consultar una base de datos central.

**Ejemplo de petición HTTP con token Bearer:**

```http
GET /api/pedidos HTTP/1.1
Host: api.ejemplo.local
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c3JfNDgyMSIsInJvbGUiOiJ1c2VyIiwiZXhwIjoxNzk4NjgwMDAwfQ.9xK7mP2vQ8rT1wZ4cL6bY3fH5jD0sN8aV2eM4uP1xQo
```

- **Ventaja clave:** escalabilidad horizontal entre APIs desacopladas, microservicios y flujos federados (OAuth 2.0 / OIDC).
- **Costo operativo:** la revocación anticipada antes de la expiración natural requiere mecanismos adicionales (tiempos de vida cortos, listas de denegación o rotación de *refresh tokens*).

---

## 2. Cookies a Fondo y Atributos de Seguridad

Una **cookie HTTP** es una pieza pequeña de estado que el servidor instruye guardar al navegador mediante `Set-Cookie`. A partir de ese momento, el navegador almacena la cookie y la reenvía automáticamente en la cabecera `Cookie` siempre que coincidan el dominio, la ruta, el protocolo y las políticas de seguridad.

**Cabecera recomendada para cookies de sesión críticas:**

```http
Set-Cookie: __Host-sid=9f8a7c6b5e4d3a21f0c4b891; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

### 2.1 Atributos y prefijos de seguridad

| Atributo / Prefijo | Comportamiento técnico | Impacto de seguridad y recomendación |
| --- | --- | --- |
| **`HttpOnly`** | Impide que JavaScript del navegador lea o modifique la cookie vía `document.cookie`. | **Obligatorio** en cookies de sesión. Corta el robo directo de sesión ante una vulnerabilidad XSS. |
| **`Secure`** | Restringe la transmisión de la cookie exclusivamente a conexiones cifradas HTTPS (TLS). | **Obligatorio** en producción. Evita captura pasiva (*sniffing*) o manipulación en redes HTTP abiertas. |
| **`SameSite=Strict`** | Bloquea el envío de la cookie en **toda** petición originada desde un sitio externo, incluidos enlaces. | Máxima defensa anti-CSRF; puede afectar usabilidad si el usuario entra desde enlaces externos esperando sesión activa. |
| **`SameSite=Lax`** | Permite envío en navegación segura de nivel superior (`GET` desde enlace), pero bloquea `POST`, formularios y `fetch` cross-site. | **Valor recomendado por defecto** en la mayoría de aplicaciones web modernas. |
| **`SameSite=None`** | Permite enviar la cookie en contextos cross-site (por ejemplo, *embeds* o SSO entre dominios). | **Exige `Secure` obligatoriamente** (si falta, el navegador la descarta). Requiere defensa anti-CSRF explícita mediante tokens. |
| **`Domain`** | Indica qué dominios y subdominios reciben la cookie (`Domain=ejemplo.com`). | **Omitir siempre que sea posible** (cookie *host-only*): así solo la recibe el host exacto y se evita que un subdominio comprometido interfiera. |
| **`Path`** | Limita el envío de la cookie a una ruta y sus subrutas (`Path=/app`). | Útil para acotar exposición superficial; no aísla orígenes de seguridad porque rutas del mismo host comparten DOM. |
| **`Expires` / `Max-Age`** | `Expires` fija una fecha absoluta; `Max-Age` define duración relativa en segundos (prioritario frente a `Expires`). | Usar `Max-Age` acotado para limitar la ventana de riesgo. Si ambos faltan, vive solo hasta cerrar el navegador (*session cookie*). |
| **Prefijo `__Host-`** | Regla estricta del navegador: obliga a incluir `Secure`, `Path=/` y **prohíbe** el atributo `Domain`. | Refuerzo recomendado para impedir que subdominios sobrescriban cookies del dominio principal. |

---

## 3. JSON Web Tokens (JWT) a Fondo

Definido en el estándar **RFC 7519**, un JWT firmado (JWS) consta de tres segmentos codificados en **Base64URL** y separados por puntos:

```text
Header . Payload . Signature
```

### 3.1 Estructura detallada

1. **Header (Encabezado):** metadatos sobre el tipo de token (`typ`) y el algoritmo criptográfico (`alg`), además de identificadores de clave (`kid`) cuando hay rotación.
   ```json
   {
     "alg": "HS256",
     "typ": "JWT"
   }
   ```
2. **Payload (Carga útil / *Claims*):** afirmaciones sobre el sujeto (`sub`), rol o permisos y vigencia temporal (`iat`, `exp`, `iss`, `aud`).
   ```json
   {
     "sub": "usr_4821",
     "name": "Ana Torres",
     "role": "user",
     "iat": 1798676400,
     "exp": 1798680000
   }
   ```
3. **Signature (Firma):** resultado criptográfico calculado sobre `Base64URL(Header) + "." + Base64URL(Payload)` con la clave secreta o privada del emisor. Garantiza **integridad y autenticidad**: si un atacante altera `"role": "user"` a `"admin"` sin conocer la clave, la firma deja de coincidir y el servidor rechaza el token.

### 3.2 Base64URL no es cifrado

Uno de los errores más frecuentes en equipos junior es confundir codificación con confidencialidad. **Base64URL es reversible por cualquiera sin contraseña**: basta copiar los dos primeros segmentos para leer todos los *claims* en texto claro.

- **Regla estricta:** nunca incluir contraseñas, secretos, claves API ni datos personales sensibles dentro de un JWT estándar (JWS). Si se requiere confidencialidad del contenido, debe usarse JWE (*JSON Web Encryption*) o mantener los datos sensibles en servidor.

### 3.3 Firma simétrica (`HS256`) vs. asimétrica (`RS256` / `EdDSA`)

| Criterio | `HS256` (HMAC + SHA-256 · Simétrico) | `RS256` / `EdDSA` (RSA / Ed25519 · Asimétrico) |
| --- | --- | --- |
| **Llaves** | Un único secreto compartido firma y verifica. | Llave privada firma (solo Auth Server); llave pública verifica (JWKS). |
| **Riesgo de compromiso** | Si cualquier servicio verificador filtra el secreto, puede **forjar tokens** de administrador. | Si un servicio verificador cae, su llave pública **no sirve para firmar** tokens falsos. |
| **Rendimiento y uso ideal** | Muy rápido; apropiado si un mismo servicio emite y valida sus tokens. | Estándar recomendado para microservicios, APIs desacopladas y OAuth 2.0 / OIDC. |

### 3.4 Dónde almacenar el JWT en el navegador: `localStorage` vs. Cookie `HttpOnly`

| Aspecto | `localStorage` / `sessionStorage` | Cookie `HttpOnly` + `Secure` + `SameSite` |
| --- | --- | --- |
| **Acceso desde JavaScript** | Totalmente legible (`localStorage.getItem(...)`). | **Bloqueado** para JavaScript (`document.cookie` no lo ve). |
| **Impacto de una falla XSS** | Robo inmediato y exfiltración directa del JWT. | Protegido contra lectura directa del token por scripts. |
| **Exposición a CSRF** | No se envía automáticamente; inmune a CSRF clásico. | Requiere `SameSite=Lax/Strict` y/o token anti-CSRF en mutaciones. |
| **Envío HTTP** | Manual vía cabecera `Authorization: Bearer <token>`. | Automático en cabecera `Cookie` según dominio, ruta y `SameSite`. |

---

## 4. Catálogo de Ataques sobre Cookies y Sesiones

### 4.1 Session Hijacking (Robo vía XSS y Sniffing sin HTTPS)

- **Mecánica paso a paso:**
  1. **Vía XSS:** la aplicación emite una cookie de sesión **sin `HttpOnly`** y presenta una falla de Cross-Site Scripting (XSS). Un script malicioso ejecutado en el navegador de la víctima lee `document.cookie` y envía el `sid` al servidor del atacante.
  2. **Vía Sniffing:** la cookie carece de la bandera **`Secure`** y el navegador realiza una petición por HTTP sin cifrar (por ejemplo, en una red Wi-Fi pública o tras un enlace `http://`). Un atacante en la red intercepta el tráfico en texto claro y captura `Cookie: sid=...`.
  3. El atacante inyecta el `sid` robado en su propio navegador y suplanta por completo a la víctima.
- **Impacto:** acceso total a la cuenta autenticada hasta que la sesión expire o sea revocada.
- **Mitigación:** configurar siempre `HttpOnly` y `Secure`, habilitar HTTPS con HSTS en todo el sitio y aplicar codificación contextual + *Content-Security-Policy* (CSP) para reducir la superficie de XSS.

### 4.2 Session Fixation (Fijación de Identificador)

- **Mecánica paso a paso:**
  1. El atacante obtiene un identificador de sesión válido previo al login (o induce a la víctima a usar un ID conocido, como `?sid=FIX901`).
  2. La víctima inicia sesión legítimamente (`POST /login`) usando ese mismo identificador.
  3. **El error del servidor:** autentica al usuario asociando los privilegios a `FIX901` **sin regenerar un nuevo ID**.
  4. El atacante reutiliza `FIX901` y obtiene acceso autenticado sin haber conocido nunca la contraseña de la víctima.
- **Impacto:** secuestro completo de la sesión inmediatamente después de que la víctima se autentique.
- **Mitigación:** regenerar e invalidar siempre el `Session ID` anterior en cada transición de privilegio (login, cambio de contraseña, elevación MFA) y jamás aceptar identificadores de sesión en parámetros de URL.

### 4.3 Cross-Site Request Forgery (CSRF)

- **Mecánica paso a paso:**
  1. La víctima mantiene una sesión activa en `app.ejemplo.local` con una cookie que carece de `SameSite` restrictivo (o usa `SameSite=None`).
  2. Mientras la sesión sigue abierta, la víctima visita una página maliciosa (`sitio-externo.test`) que contiene un formulario oculto o petición automática `POST https://app.ejemplo.local/cuenta/cambiar-correo`.
  3. El navegador adjunta automáticamente `Cookie: sid=...` porque la petición va dirigida a `app.ejemplo.local`.
  4. El servidor ejecuta el cambio al ver una cookie válida sin comprobar si la petición fue iniciada intencionalmente por el usuario desde su propia interfaz.
- **Impacto:** ejecución no autorizada de acciones sensibles (transferencias, cambios de correo o contraseña, creación de administradores) bajo la identidad de la víctima.
- **Mitigación:** establecer `SameSite=Lax` o `Strict` en las cookies de sesión y exigir **tokens anti-CSRF** impredecibles ligados a la sesión en toda operación que modifique estado, complementado con verificación de cabeceras `Origin`/`Referer`.

### 4.4 Cookie Poisoning (Manipulación de Cookies en Cliente)

- **Mecánica paso a paso:**
  1. Una aplicación guarda atributos de autorización o negocio directamente en cookies legibles y sin protección criptográfica (por ejemplo: `Cookie: user=ana; role=user` o `account_id=104`).
  2. El atacante abre las DevTools del navegador o intercepta su propia petición y modifica la cookie a `role=admin` o `account_id=105`.
  3. El servidor lee el valor manipulado sin verificar firma ni consultar el estado real en backend, otorgando acceso administrativo o acceso horizontal a cuentas ajenas.
- **Impacto:** escalada de privilegios trivial y elusión de controles de autorización.
- **Mitigación:** mantener el estado autoritativo exclusivamente en el servidor detrás de un `sid` opaco aleatorio; si una cookie debe transportar datos en cliente, proteger su integridad con firma HMAC verificada en servidor o cifrado autenticado (AEAD).

---

## 5. Errores Críticos y Ataques a JWT

1. **Aceptar `alg: "none"` (Omisión de firma):** algunas implementaciones antiguas o mal configuradas confían en el campo `alg` que envía el cliente dentro del Header. Si el atacante modifica `alg` a `"none"`, cambia `role` a `"admin"` y elimina la firma, el servidor acepta el token forjado.
   - **Mitigación:** configurar en la librería una **lista blanca estricta** de algoritmos permitidos en servidor (ej. solo `["RS256"]`), ignorando `alg: none`.
2. **Secretos `HS256` débiles o predecibles:** usar palabras de diccionario o cadenas cortas permite a un atacante capturar un JWT válido y ejecutar fuerza bruta *offline* hasta descubrir el secreto y firmar sus propios tokens.
   - **Mitigación:** emplear secretos aleatorios de al menos **256 bits** de entropía o migrar a esquemas asimétricos (`RS256` / `EdDSA`).
3. **Falta de expiración (`exp`) y estrategia de revocación:** un JWT sin fecha de expiración o con vida de varios días sigue siendo válido aunque el usuario cierre sesión o su cuenta sea comprometida.
   - **Mitigación:** definir *Access Tokens* de vida corta (5 a 15 minutos), validar siempre `exp`, `nbf`, `iss` y `aud`, e implementar rotación de *Refresh Tokens* con detección de reuso o lista de revocación (*denylist*) para eventos críticos.

---

## 6. Matriz Comparativa Final: Cookies Stateful vs. JWT

| Dimensión | Cookie de Sesión Stateful (Opaca) | JSON Web Token (JWT) |
| --- | --- | --- |
| **Dónde vive el estado** | En el servidor (Redis / DB). | En el propio token transportado por el cliente. |
| **Tamaño por petición** | Muy reducido (~16–32 bytes de `sid`). | Mayor (Header + Claims + Firma, varios cientos de bytes). |
| **Revocación inmediata** | **Nativa e instantánea** borrando el registro en servidor. | Compleja; requiere TTL corto + *denylist* o rotación de *refresh tokens*. |
| **Escalabilidad entre APIs** | Requiere almacén compartido (ej. Redis) entre servicios. | Verificación local sin estado compartido (ideal con `RS256`). |
| **Visibilidad de datos** | Cero información expuesta en el cliente. | Payload legible en Base64URL (prohibido guardar secretos). |
| **Riesgos predominantes** | CSRF (sin `SameSite`/token), *Session Fixation*, XSS si falta `HttpOnly`. | Almacenamiento en `localStorage` (XSS), `alg: none`, secretos débiles, tokens eternos. |
| **Escenario recomendado** | Aplicaciones web tradicionales, paneles administrativos, banca. | APIs REST desacopladas, microservicios, SSO / OAuth 2.0 / OIDC. |

---

## 7. Checklist de Hardening (Basado en OWASP Session Management)

- [ ] **Entropía del identificador:** generar `Session ID` con un CSPRNG de al menos 128 bits; nunca usar secuencias, correos ni marcas de tiempo.
- [ ] **Regeneración tras autenticación:** emitir un nuevo `Session ID` e invalidar el anterior en cada login, reautenticación o cambio de rol (*previene Session Fixation*).
- [ ] **Banderas obligatorias en cookies:** configurar `HttpOnly`, `Secure`, `SameSite=Lax` (o `Strict`) y evaluar el prefijo `__Host-` para cookies de sesión críticas.
- [ ] **Expiración acotada y logout real:** definir tiempo máximo de inactividad (`Max-Age`), tiempo absoluto de sesión y destruir el registro en el servidor al cerrar sesión.
- [ ] **Defensa anti-CSRF en profundidad:** combinar `SameSite` con tokens anti-CSRF sincronizados en operaciones que modifiquen estado y validación de `Origin`/`Referer`.
- [ ] **Cero confianza en estado sin firma:** nunca aceptar roles, precios o `user_id` desde cookies editables sin respaldo en servidor o firma HMAC válida.
- [ ] **Validación estricta de JWT:** forzar lista blanca de algoritmo en servidor (prohibir `alg: none`), validar firma, `exp`, `nbf`, `iss` y `aud` en cada petición.
- [ ] **Higiene de almacenamiento y claves:** evitar `localStorage` para tokens sensibles en apps web cuando exista alternativa con cookie `HttpOnly`; rotar llaves periódicamente (`kid`/JWKS) y usar secretos HS256 ≥ 256 bits.
- [ ] **Transporte y cabeceras:** forzar HTTPS extremo a extremo con HSTS y desplegar *Content-Security-Policy* (CSP) para mitigar XSS.
