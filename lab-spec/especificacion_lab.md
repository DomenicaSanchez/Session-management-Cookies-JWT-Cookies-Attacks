# Especificación Técnica del Laboratorio Práctico

**Duración del bloque:** 35 minutos  
**Audiencia:** 30 participantes concurrentes  
**Modalidad:** Entorno web vulnerable controlado con retos progresivos orientados a inspección HTTP, análisis de sesiones y endurecimiento.

---

## 1. Arquitectura recomendada para 30 usuarios concurrentes

Para una práctica de 35 minutos con 30 asistentes, el objetivo principal es **cero fricción de arranque** y **aislamiento suficiente** para que las acciones de un participante (p. ej., manipulación de sesión o pruebas CSRF) no alteren el estado de los demás.

### Topología sugerida

```text
[30 Participantes (Navegador + DevTools)]
                 │ HTTPS / HTTP local (Puerto 80/443)
                 ▼
       [Reverse Proxy: Nginx]
        ├── /          -> Portal del Laboratorio & Verificador de Retos (Stateless / SQLite WAL)
        ├── /app-a/    -> Módulo Retos 1-4 (App Web Express/Flask con estado aislado por prefijo/cookie de participante)
        └── /app-b/    -> Módulo Reto 5 (API JWT en Node.js / Python)
```

### Decisiones clave de diseño operativo
1. **Aislamiento por sesión de participante (*Per-User Namespace*):** En lugar de levantar 30 contenedores separados por usuario (que consumen memoria innecesaria para un taller de 35 min), la aplicación asigna al inicio un `participant_id` único (vía token de sala o registro rápido de alias) que aisla en memoria/SQLite los registros y estados de cada participante.
2. **Alternativa de contenedores por equipo:** Si se dispone de un servidor con 8+ vCPU y 16 GB RAM, puede desplegarse un contenedor por cada pareja (15 instancias) mediante `docker compose` y ruteo por subdominio/puerto en Nginx.
3. **Requisitos mínimos del host (arquitectura unificada con aislamiento lógico):**
   - **CPU:** 4 vCPU.
   - **RAM:** 4–8 GB.
   - **Red:** Red local de alta capacidad o instancia cloud en la misma región que la audiencia, con acceso permitido a los puertos `80`/`443`.
   - **Stack sugerido:** Docker Compose v2 (`nginx:alpine`, `app-session-lab` en Node 20 o Python 3.12 FastAPI, `score-validator`).

### Reglas de seguridad del entorno de laboratorio
- Red aislada sin acceso saliente a Internet desde los contenedores de la app vulnerable.
- Rate limiting suave en Nginx (p. ej. `30 req/s` por IP) para tolerar pruebas manuales y de diccionario ligero sin saturar el host.
- Reseteo de estado individual disponible mediante botón `"Reiniciar mi entorno"` en el portal de cada participante.

---

## 2. Diseño de retos progresivos (35 minutos)

Cada reto sigue un ciclo de 6 a 7 minutos promedio e incluye validación automática en el portal del laboratorio mediante verificación de estado o token de comprobación dinámico por instancia.

| Reto | Tema central | Tiempo est. | Nivel |
| --- | --- | --- | --- |
| **Reto 1** | Inspección de atributos de Cookie (`HttpOnly`, `Secure`, `SameSite`) | 5 min | Introductorio |
| **Reto 2** | Exposición de sesión por ausencia de `HttpOnly` (escenario XSS controlado) | 7 min | Básico |
| **Reto 3** | *Session Fixation* por no regenerar el identificador tras login | 7 min | Intermedio |
| **Reto 4** | *Cross-Site Request Forgery* (CSRF) por ausencia de `SameSite` y token | 8 min | Intermedio |
| **Reto 5** | Validación débil de JWT (`alg: none` / secreto débil) | 8 min | Intermedio-Avanzado |

---

### Reto 1: Auditoría de atributos de cookie
- **Objetivo:** Identificar qué atributos de seguridad faltan en la cookie de sesión emitida tras el inicio de sesión y comprender el riesgo operativo de cada omisión.
- **Mecanismo subyacente:** Cuando el servidor emite una cookie mediante `Set-Cookie` sin `HttpOnly`, `Secure` ni `SameSite`, el navegador permite que scripts en el mismo origen lean su valor, autoriza su transmisión en canales sin cifrar y la adjunta en peticiones iniciadas desde sitios externos. Auditar estos atributos desde las herramientas de desarrollo permite detectar exposición innecesaria de la sesión antes de analizar la lógica de la aplicación.
- **Flujo del participante:**
  1. Iniciar sesión con las credenciales de invitado provistas en el portal del reto.
  2. Abrir DevTools (`Application` / `Storage` → `Cookies` y pestaña `Network`) y observar la cabecera de respuesta `Set-Cookie`.
  3. Responder en el formulario de validación qué banderas están ausentes y seleccionar la configuración recomendada para un entorno productivo sobre HTTPS.
- **Pistas progresivas:**
  - *Pista 1 (min 2):* Revisa la respuesta del endpoint de autenticación en la pestaña *Network*, no solo el almacén de cookies.
  - *Pista 2 (min 4):* Compara las columnas `HttpOnly`, `Secure` y `SameSite` con la tabla vista en la diapositiva 5.
- **Validación:** El portal verifica la coincidencia de los atributos faltantes detectados en la instancia y emite la confirmación del reto al completar el diagnóstico.

---

### Reto 2: Exposición de cookie de sesión en cliente
- **Objetivo:** Comprobar cómo la ausencia del atributo `HttpOnly` permite que una funcionalidad vulnerable a inyección en cliente acceda al identificador de sesión de un usuario simulado (bot evaluador aislado).
- **Mecanismo subyacente:** Si una aplicación renderiza entrada de usuario sin codificación contextual adecuada y la cookie de sesión carece de `HttpOnly`, cualquier código ejecutado en el contexto del origen puede consultar `document.cookie` y exfiltrar el identificador. Restringir la cookie con `HttpOnly` corta este canal de lectura incluso cuando persiste un defecto de saneamiento en la interfaz.
- **Flujo del participante:**
  1. Explorar el módulo de notas/comentarios del perfil y verificar si la cookie de sesión es visible desde la consola del navegador.
  2. Enviar una entrada de prueba en el campo vulnerable que interactúe con el visor del bot evaluador del laboratorio (receptor interno aislado).
  3. Utilizar la sesión obtenida del bot en la instancia propia para acceder al panel de verificación y registrar la remediación correcta (`HttpOnly` + codificación de salida).
- **Pistas progresivas:**
  - *Pista 1 (min 2):* Ejecuta `document.cookie` en la consola de DevTools para confirmar si la cookie de sesión es legible desde JavaScript.
  - *Pista 2 (min 5):* El bot simulado abre periódicamente la vista de comentarios dentro de tu mismo `participant_id` y solo envía eventos hacia el colector interno del laboratorio.
- **Validación:** Al acceder al endpoint de verificación con la sesión del usuario objetivo dentro del namespace del participante, el backend genera un token dinámico de confirmación único por sesión.

---

### Reto 3: Session Fixation en el flujo de autenticación
- **Objetivo:** Demostrar la vulnerabilidad que ocurre cuando el servidor acepta un identificador de sesión previo al inicio de sesión y no lo regenera tras autenticar al usuario.
- **Mecanismo subyacente:** En *Session Fixation*, un identificador asignado o aceptado antes de la autenticación conserva el mismo valor después de validar credenciales válidas. Debido a que el vínculo entre identificador y cuenta autenticada se establece sin rotación, cualquier actor que conociera previamente ese identificador hereda el estado autenticado de la víctima.
- **Flujo del participante:**
  1. Observar cómo la aplicación acepta o asigna un identificador de sesión previo al login y comprobar si cambia después de enviar credenciales válidas.
  2. Utilizar el flujo asistido del laboratorio donde un usuario simulado inicia sesión manteniendo el identificador previo asignado en la URL o cookie inicial.
  3. Confirmar la suplantación dentro del espacio aislado y señalar en el código de referencia el punto exacto donde debe invocarse la regeneración de sesión.
- **Pistas progresivas:**
  - *Pista 1 (min 2):* Compara el valor de la cookie de sesión *antes* y *después* de completar el formulario de login.
  - *Pista 2 (min 5):* Observa si el endpoint de inicio de sesión acepta parámetros o cookies preexistentes sin invalidarlas.
- **Validación:** El verificador comprueba que el participante accedió al recurso protegido del usuario simulado conservando el identificador previo al login, otorgando el token de validación del reto.

---

### Reto 4: Cross-Site Request Forgery (CSRF) en cambio de estado
- **Objetivo:** Comprender cómo el envío automático de cookies permite ejecutar acciones no deseadas desde un origen externo cuando faltan `SameSite` y tokens anti-CSRF.
- **Mecanismo subyacente:** Los navegadores adjuntan cookies automáticamente en solicitudes dirigidas al dominio de origen de la cookie, incluso si la petición se origina desde una página de terceros. Cuando una operación que modifica estado carece de un token secreto impredecible vinculado a la sesión y la cookie utiliza políticas permisivas (`SameSite=None` o ausencia de restricción), una solicitud forjada desde otro origen se procesa con la autoridad del usuario autenticado.
- **Flujo del participante:**
  1. Inspeccionar la petición de cambio de correo o transferencia de puntos en la app del laboratorio y verificar si incluye algún token CSRF o cabecera personalizada.
  2. Construir en el editor de "Sitio Externo Simulado" del portal la solicitud hacia el endpoint vulnerable para que sea evaluada por el navegador simulado autenticado.
  3. Verificar el cambio de estado en el perfil simulado y aplicar en la configuración del reto la combinación de `SameSite=Lax`/`Strict` y token anti-CSRF.
- **Pistas progresivas:**
  - *Pista 1 (min 2):* Revisa en *Network* qué cabeceras y campos de formulario se envían al actualizar el correo del perfil.
  - *Pista 2 (min 5):* El navegador simulado ya posee una sesión activa en `/app-a/` y visitará la página externa que configures dentro del sandbox del taller.
- **Validación:** El backend detecta la transición de estado ejecutada desde el origen externo simulado dentro del namespace del participante y habilita la confirmación del reto.

---

### Reto 5: Validación deficiente de JWT
- **Objetivo:** Identificar errores de verificación criptográfica y de diseño de *claims* en una API REST basada en JSON Web Tokens.
- **Mecanismo subyacente:** Un JWT solo garantiza integridad si el servidor impone una lista blanca estricta del algoritmo esperado, verifica la firma con un secreto de alta entropía (en esquemas simétricos) o clave pública confiable (en esquemas asimétricos) y exige validez temporal (`exp`). Si el validador confía en el campo `alg` declarado en el encabezado no verificado o emplea un secreto débil, la confianza en los *claims* de autorización queda comprometida.
- **Flujo del participante:**
  1. Autenticarse contra `/app-b/login` para obtener un JWT de usuario estándar y decodificar sus tres secciones en DevTools o en el visualizador local (`slides/index.html`).
  2. Analizar los atributos del header y payload (`alg`, `role`, ausencia o presencia de `exp`) y consultar el endpoint administrativo `/app-b/admin`.
  3. Identificar en la respuesta de error o en el código de verificación expuesto en modo lectura cuál es la falla de validación del servidor (aceptación de algoritmo inseguro o secreto débil de prueba) y probar la transición de privilegios en el entorno aislado.
  4. Seleccionar el conjunto de controles de remediación: fijación explícita de algoritmo permitido, secreto de 256+ bits (o migración a `RS256`) y validación obligatoria de `exp`.
- **Pistas progresivas:**
  - *Pista 1 (min 2):* Decodifica el header y el payload; observa qué algoritmo y qué campo determinan el rol del usuario.
  - *Pista 2 (min 5):* Revisa la política de verificación descrita en el panel del reto: ¿el servidor restringe el algoritmo permitido antes de verificar?
- **Validación:** El endpoint `/app-b/admin` verifica la presentación de un token aceptado por el validador vulnerable dentro del entorno del participante y devuelve una marca dinámica de finalización.

---

## 3. Criterios de cierre y preparación para desarrollo

Antes de iniciar la implementación del código del laboratorio, deben cumplirse los siguientes criterios de aceptación:

1. **Aislamiento verificado:** Dos navegadores en modo incógnito simultáneos reciben distintos `participant_id` y el progreso o explotación en uno no altera la sesión ni el estado del otro.
2. **Prueba de carga mínima:** Simulación de 30 usuarios concurrentes completando login, consulta de endpoints y resets sin errores `5xx` ni latencia superior a 300 ms por petición.
3. **Bot evaluador determinista:** Los bots simulados para los retos 2, 3 y 4 ejecutan su ciclo en menos de 5 segundos tras la acción del participante y registran logs claros en caso de fallo.
4. **Reset en un clic:** Cada participante puede reiniciar sus datos y estado de retos de forma autónoma sin intervención de los instructores.
5. **Material de respaldo offline:** El paquete de Docker Compose puede levantarse en red local (LAN) sin depender de conectividad a Internet durante la sesión.
