---
name: expo-session-security
description: Crea y mejora el material de la exposición técnica interactiva (máx. 25 min, 3 expositores, 30 estudiantes junior) sobre "Session Management (Cookies, JWT) & Cookie Attacks": diapositivas HTML/SVG/JS autocontenidas con figuras interactivas, analogías visuales, controles tipo reproductor y guiones orales. Úsala al crear, editar o revisar slides, diagramas o guiones de esta exposición. NO construye el laboratorio práctico.
---

# expo-session-security

Material de la exposición **Session Management (Cookies, JWT) & Cookie Attacks**.
Audiencia: 30 estudiantes/junior que ven el tema por primera vez. Duración: **≤ 25 min**. Equipo: **3 expositores**.
Todas las reglas son **obligatorias** en cada invocación. Al terminar, ejecuta el checklist final.

## Ubicación de salida
- Presentación: `slides-interactive/index.html` (autocontenido) + `slides-interactive/GUIA_CANVA_RESPALDO.md`.
- Guion: `script/guion_exposicion.md`. Documentación: `docs/guia_session_management.md`. Resumen: `README.md`.
- Mejora lo existente en lugar de duplicar. No toques `lab-spec/`.

## 1. Pedagogía
- **Una diapositiva = un solo concepto o ataque.** Ciclo: **Qué es → Cómo funciona paso a paso → Qué sale mal → Cómo se defiende.**
- Define cada término al primer uso con una frase simple; asume que es la primera vez que lo ven.
- **Máx. 20–30 palabras de texto base por slide** (título + lead + etiquetas). La explicación vive en la figura, la analogía y el guion oral.
- Etiquetas de nodos/flechas: 1–3 palabras. Nada de párrafos ni viñetas largas.

## 2. Una figura interactiva por concepto (obligatorio)
- **Ninguna slide de concepto o ataque puede ser solo texto ni una caja estática.** Cada idea clave lleva una figura SVG/HTML que el expositor manipula en vivo (clic, toggle, slider, arrastre o editor).
- Si una slide no tiene interacción verificable, se rediseña antes de entregar.
- Prioridad: SVG inline + HTML/CSS/JS vanilla, sin build ni CDN, rutas relativas, funcional en GitHub Pages y abriendo `index.html`.

## 3. Analogías interactivas (obligatorio)
Cada tema principal se explica con una **analogía cotidiana visual e interactiva**, no solo escrita:

| Tema | Analogía base |
|---|---|
| HTTP stateless | Cliente con amnesia: cada visita olvida quién eres |
| Cookie | Pulsera de evento: la entregan una vez y la muestras en cada puerta |
| JWT | Pase VIP con sello de agua/firma: se verifica sin llamar a nadie |
| Session Fixation | Darle a alguien una pulsera ya anotada por el atacante |
| CSRF | Engañar a quien ya trae la pulsera puesta para que firme un pedido |

- Usa la misma analogía de forma consistente en slide, guion y respaldo.
- **Toggle "Ver Analogía / Ver Técnico"** en todas las slides clave (mínimo: stateless, cookie, JWT, fixation, CSRF y cualquier otra de concepto central): la misma escena cambia de personajes/objetos (analogía) a cabeceras HTTP/tokens reales (técnico), conservando posiciones y pasos para que el público mapee uno a uno.
- Orden recomendado en vivo: primero Analogía, luego Técnico.

## 4. Controles tipo reproductor (obligatorio)
Todo diagrama de secuencia o ataque incluye una barra de controles visible y clara:
- **▶ Reproducir / ⏸ Pausa** (autoavance ~1.5–2 s por paso), **◀ Paso anterior / Paso siguiente ▶**, **↺ Reiniciar**.
- **Indicador de paso actual** (`Paso 2 de 4`) + barra de progreso del diagrama.
- Teclado: `Espacio` = reproducir/pausa o siguiente paso, `←/→` = paso, `R` = reiniciar (sin chocar con la navegación entre slides).
- Animaciones suaves y con función (≤ 900 ms por transición): paquetes viajando entre nodos, nodo activo iluminado y el resto atenuado (~35 %), **bloqueo visible con escudo/sello + ✕** al activar la protección.
- En slides de ataque: **toggle Vulnerable ↔ Protegido** sobre la misma escena; al cambiar, el reproductor se reinicia en el paso 1.
- Respeta `prefers-reduced-motion` (sin viaje de paquetes; solo cambio de estado). Nada decorativo.

## 5. Diseño visual amigable y profesional
- Estética **limpia, luminosa y espaciada**, tipo producto educativo moderno: fondo claro (`#FAFAF7`/blanco), tarjetas con borde fino, esquinas suaves, mucho aire.
- **Prohibido:** consola oscura saturada (bloques de código con fondo negro dominante), degradados morado/neón/IA, glow, glassmorphism, sombras pesadas, candados flotantes, stock-art, emojis decorativos, muros de texto. Los fragmentos HTTP van en tarjetas claras con tipografía monoespaciada y resaltado de color.
- Tipografía sans del sistema, legible; mono solo para cabeceras/tokens. Texto ≥ 24 px proyectado (≥ 14 px en etiquetas SVG). Contraste WCAG AA.
- **Layout sin desbordes:** cero texto encimado, cortado o fuera de su caja a **1920×1080 y 1366×768**. Usa `viewBox` coherente, `text-anchor`, medidas con margen de seguridad, `clamp()` para tamaños y grids/flex en el HTML. Verifica ambas resoluciones antes de entregar.
- Tarjetas y SVG alineados a una cuadrícula; mismos márgenes y alturas de controles en todas las slides.

### Código de colores (variables CSS, consistente en toda la presentación)
| Rol | Color | Variable |
|---|---|---|
| Navegador / Cliente | azul `#2563EB` (suave `#DBEAFE`) | `--client` |
| Servidor / Backend | verde esmeralda `#047857` / grafito `#2B2F36` | `--server` |
| Cookie / Sesión / JWT válido | teal `#0D9488` (suave `#CCFBF1`) | `--valid` |
| Atacante / Riesgo / Vulnerabilidad | rojo coral `#F0605D` / ámbar `#D97706` | `--attack` |
| Defensa activa (`HttpOnly`, `Secure`, `SameSite`, firma válida) | azul/verde `#0EA5A4` + **badge claro** (escudo + etiqueta, ej. "HttpOnly activo") | `--defense` |

- Un color = un significado; el rojo es solo para ataque/riesgo. Añade forma/icono además del color (accesibilidad). Leyenda mínima en portada y en el pie.

## 6. Puente al laboratorio
- **Cada concepto o ataque cierra con una micro-etiqueta visual** fija al pie de la slide: `🧪 Qué observarás en el lab:` + **1 línea breve** (≤ 15 palabras, ej. "Verás `document.cookie` vacío al activar HttpOnly").
- Mismo estilo en todas (badge ámbar claro/teal suave, misma posición); no cuenta como parte de las 20–30 palabras pero sí debe ser corta.
- Solo describe qué se **observa**; no explica pasos del lab, ejercicios ni código (alcance en la sección 8).

## 7. Tiempo y equipo
- **14–16 diapositivas totales** (portada y cierre incluidos). Nunca más de 16. ~1.5 min/slide; total ≤ 25 min con margen.
- **Reparto equitativo entre 3 expositores** (~8 min c/u, 4–6 slides c/u), con frase puente natural entre bloques:

| Expositor | Bloque | Minutos |
|---|---|---|
| E1 | HTTP stateless, cookie y flags | 0–8 |
| E2 | Sesión vs. JWT, firma, almacenamiento, decisión | 8–17 |
| E3 | Ataques (XSS/sniffing, fixation, CSRF, poisoning), fallas JWT, OWASP, cierre | 17–25 |

- 1–2 momentos de interacción con el público ("¿Vulnerable o protegido?", mano alzada) dentro del tiempo.

### Guion por slide (obligatorio, `script/guion_exposicion.md`)
```
### Slide N — Título · Expositor X · ⏱ ~1:30 (mm:ss – mm:ss)
**Clic/animación:** 0. al entrar … | 1. Toggle "Ver Analogía" … | 2. ▶ Reproducir / Paso 2 de 4 … | T. Toggle "Protegido" …
**Texto en slide (palabras: NN):** "…"
**Analogía:** "…"
**Qué observarás en el lab:** "…"
**Guion hablado:** "…" (2–5 frases, natural, conversacional)
**Puente:** "…" (solo si cambia de expositor)
```
- Indica exactamente qué botón del reproductor o toggle accionar y cuándo hablar. Empieza por la analogía, luego el detalle técnico. Sin sonar a manual.

## 8. Restricción de alcance
- **No** diseñar, especificar ni construir el laboratorio (ni app vulnerable, Docker, ejercicios o retos). No modificar `lab-spec/`.
- Única mención: micro-etiquetas "Qué observarás en el lab" y la **última slide** con "**Ahora pasamos al laboratorio práctico**".
- No inventar estadísticas, CVE ni casos reales sin fuente verificada.

## Flujo al invocar
1. Leer `slides-interactive/`, `script/`, `docs/` y `README.md`; decidir crear o mejorar.
2. Auditar contra el checklist y listar incumplimientos.
3. Corregir/implementar (SVG + CSS vars + JS vanilla) y actualizar guion, respaldo y README en sincronía.
4. Probar en 1920×1080 y 1366×768, revisar sintaxis JS y completar el checklist.

## Checklist final
- [ ] 14–16 slides; la última es la transición al laboratorio; ≤ 25 min; 3 expositores equilibrados (±1 min) con puentes.
- [ ] Un concepto/ataque por slide; ciclo Qué es → Cómo → Qué sale mal → Defensa.
- [ ] ≤ 30 palabras de texto base por slide (contadas en el guion).
- [ ] **Cada slide de concepto/ataque tiene figura interactiva** (ninguna solo texto/estática).
- [ ] **Analogía visual interactiva por tema** y toggle **Ver Analogía / Ver Técnico** en slides clave.
- [ ] **Reproductor** en todo diagrama de secuencia/ataque: Reproducir/Pausa, Anterior/Siguiente, Reiniciar y `Paso X de N`.
- [ ] Toggle Vulnerable/Protegido con bloqueo visible (escudo/sello ✕ + badge) en ataques.
- [ ] Estética luminosa, sin consola oscura dominante, sin degradados morado/neón/IA, sin candados flotantes ni muros de texto.
- [ ] Cero texto encimado/cortado/desbordado en 1920×1080 y 1366×768.
- [ ] Colores según tabla vía variables CSS, con leyenda e iconos; `prefers-reduced-motion` respetado.
- [ ] **Micro-etiqueta "Qué observarás en el lab"** (1 línea) en cada concepto/ataque.
- [ ] Autocontenido y compatible con GitHub Pages; guion con clics/controles exactos y tono natural.
- [ ] Nada del laboratorio construido.
