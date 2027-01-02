# Session Management (Cookies, JWT) & Cookie Attacks

Material oficial de la exposición técnica interactiva sobre **gestión de sesiones en aplicaciones web**, **Cookies**, **JSON Web Tokens (JWT)** y **vectores de ataque sobre sesiones**, junto con sus controles de defensa.

- **Duración de la exposición:** máximo 25 minutos.
- **Expositores:** 3 personas (división equitativa).
- **Audiencia:** 30 estudiantes / perfiles junior.
- **Alcance:** esta fase cubre exclusivamente el material de la exposición y cierra con la diapositiva de pase al laboratorio práctico.

---

## Estructura del repositorio

```text
Session-management-Cookies-JWT-Cookies-Attacks/
├── .agents/skills/
│   ├── expo-session-security/SKILL.md         # Reglas pedagógicas, visuales y de tiempo de esta exposición
│   └── presentacion-academica-interactiva/    # Skill de rigor académico (Qué/Cómo/Por qué, sustento y Q&A)
├── README.md                                  # Resumen, agenda de 25 min, mapa de colores y guía de uso
├── docs/
│   └── guia_session_management.md             # Documentación técnica lista para exportar a Word (.docx)
├── slides-interactive/
│   ├── index.html                             # Presentación interactiva (16 slides + 5 anexos Q&A autocontenidos)
│   └── GUIA_CANVA_RESPALDO.md                 # Respaldo visual estático por slide y anexos para Canva / PowerPoint
└── script/
    └── guion_exposicion.md                    # Guion sincronizado (25 min), especificación de widgets y notas Q&A
```

---

## Agenda de la exposición (25 minutos)

| Bloque | Horario | Duración | Responsable | Diapositivas | Contenido principal |
| --- | --- | --- | --- | --- | --- |
| **1. Fundamentos y Cookies** | 00:00 – 08:00 | 8 min | **Persona 1** | 1 – 5 | HTTP *stateless*, *stateful* vs. *stateless*, ciclo de vida de una cookie en vivo y atributos (`HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`, `Max-Age`). |
| **2. JWT y Almacenamiento** | 08:00 – 17:00 | 9 min | **Persona 2** | 6 – 10 | Por qué nacen los JWT, anatomía `Header.Payload.Signature` en vivo, `HS256` vs. `RS256`, `localStorage` vs. cookie `HttpOnly` y criterio de decisión. |
| **3. Ataques y Defensas** | 17:00 – 25:00 | 8 min | **Persona 3** | 11 – 16 | Simuladores *Vulnerable vs. Protegido* (XSS/sniffing, *Session Fixation*, CSRF, *Cookie Poisoning*), fallas JWT, reglas OWASP y pase al laboratorio. |

---

## Mapa de colores de los diagramas

Todos los diagramas SVG y visualizadores en [slides-interactive/index.html](slides-interactive/index.html) mantienen un código cromático funcional consistente (acompañado de formas geométricas para accesibilidad):

| Rol en el diagrama | Color | Forma / Indicador | Significado |
| --- | --- | --- | --- |
| **Navegador / Cliente** | Azul claro / cobalto (`#2563EB`) | Cuadrado | Origen del usuario, almacén de cookies, navegador y JS en cliente. |
| **Servidor / Backend** | Grafito / verde esmeralda (`#2B2F36` / `#047857`) | Cilindro / caja | Aplicación web, Redis / almacén de sesiones y APIs verificadoras. |
| **Cookie / Sesión / Token válido** | Verde / teal (`#0D9488`) | Círculo | Credenciales válidas, sesiones activas y firmas correctas. |
| **Atacante / Flujo malicioso / Fallo** | Rojo coral / ámbar (`#F0605D` / `#D97706`) | Triángulo | Actor malicioso, fuga de datos, firma rota y configuración riesgosa. |
| **Mecanismo de defensa** | Azul/verde (`#0EA5A4`) | Escudo + `✕` | `HttpOnly`, `Secure`, `SameSite`, regeneración de ID y firma válida bloqueando ataques. |

---

## Cómo abrir la presentación interactiva

La presentación [slides-interactive/index.html](slides-interactive/index.html) es 100 % autocontenida (HTML, CSS, SVG inline y JavaScript vanilla sin dependencias externas ni paso de compilación).

### Opción 1: Abrir directamente en el navegador
```bash
xdg-open slides-interactive/index.html   # Linux
open slides-interactive/index.html       # macOS
```

### Opción 2: Servidor HTTP local
```bash
python3 -m http.server 8080 --directory slides-interactive
```
Luego abre `http://localhost:8080`.

### Presentación en vivo (GitHub Pages)
- **URL pública:** `https://domenicasanchez.github.io/Session-management-Cookies-JWT-Cookies-Attacks/`
- El despliegue se actualiza automáticamente en cada `push` a `main` publicando el contenido de `slides-interactive/` mediante [deploy-pages.yml](.github/workflows/deploy-pages.yml).

### Opción 3: Activar el despliegue automático
1. Sube el repositorio a `main` en GitHub.
2. En GitHub ve a **Settings → Pages → Build and deployment**.
3. En **Source**, selecciona **GitHub Actions**.

### Controles durante la exposición
- `→` / `←` (o botones **Anterior / Siguiente**): avanzar o retroceder paso dentro de la figura interactiva (y cambiar de slide al inicio/final).
- `Espacio` (o **▶ Reproducir / ⏸ Pausa**): reproducir o pausar la animación paso a paso.
- `R` (o **↺ Reiniciar**): volver al paso 1 de la figura actual.
- `N` (o botón **Sustento (N)**): abrir la ficha académica de la slide activa (*Qué / Cómo / Por qué*, sustento verificable y respuesta corta a pregunta difícil).
- `Q` (o botón **Anexos Q&A (5)**): alternar entre la exposición principal (`01–16`) y las 5 diapositivas interactivas de defensa (`A1–A5`).
- `PgUp` / `PgDn` (o botones **◀ Slide / Slide ▶**): cambiar directamente de diapositiva.
- **Ver Analogía / Ver Técnico** y **Vulnerable / Protegido**: alternan entre analogía cotidiana e intercambio HTTP real, o muestran el bloqueo defensivo.
- **Reloj superior (`Iniciar reloj`)**: cronómetro integrado para controlar los 25 minutos en vivo.
- **Índice**: salto directo a cualquier diapositiva o anexo Q&A.

---

## Materiales complementarios

- **Documentación técnica para Word:** [docs/guia_session_management.md](docs/guia_session_management.md) (lista para exportar a `.docx`).
- **Guion oral sincronizado:** [script/guion_exposicion.md](script/guion_exposicion.md) (tiempos, acciones en pantalla, analogías y transiciones entre los 3 expositores).
- **Respaldo estático:** [slides-interactive/GUIA_CANVA_RESPALDO.md](slides-interactive/GUIA_CANVA_RESPALDO.md) (especificación lámina por lámina para Canva o PowerPoint).
