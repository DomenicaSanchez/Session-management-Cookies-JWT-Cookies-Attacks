---
name: presentacion-academica-interactiva
description: >-
  Crea, audita y mejora presentaciones académicas y técnicas interactivas con rigor
  conceptual (Qué, Cómo, Por qué), sustento verificable, controles interactivos de
  causa-efecto, anexos de Q&A/defensa y dirección de arte editorial sobria (sin estética IA
  genérica). Úsala al diseñar, redactar, revisar o convertir exposiciones en slides
  interactivas con notas del expositor.
---

# Presentación Académica Interactiva (Sin estética IA)

## Objetivo
Generar presentaciones interactivas de nivel académico y profesional, claras para cualquier público, sustentadas con rigor y preparadas para defenderse en una ronda de preguntas.

## Principios de contenido (Qué, Cómo, Por qué)
1. Cada diapositiva o sección debe responder explícitamente:
   - **Qué**: definición breve, sin jerga innecesaria.
   - **Cómo**: mecanismo o secuencia observable.
   - **Por qué**: causalidad, fundamentos o supuestos detrás del fenómeno.
2. **Sustento verificable**: distingue siempre entre **hecho/dato** (estándar, RFC, especificación o evidencia citada), **modelo teórico** (abstracción o analogía), **supuesto** e **interpretación**. Si falta un dato exacto o fuente, márcalo como `[verificar]` en lugar de inventarlo.
3. **Ejemplos interactivos con propósito**: cada concepto clave debe tener al menos un control o simulación útil (sliders, toggles, escenarios, casos límite o comparador antes/después) que muestre *causa → efecto*. Si un widget no enseña algo nuevo, elimínalo.
4. **Sección de Q&A / Defensa**: incluye diapositivas de respaldo (objeciones frecuentes, limitaciones, excepciones y trade-offs) accesibles sin contaminar el flujo principal.

## Dirección de arte (Anti-"IA genérica")
- **Paleta editorial sobria**: 1 fondo claro principal (p. ej. marfil `#FAFAF7` o gris muy suave), 1 color de tinta principal, 1 color de acento académico sobrio (p. ej. azul pizarra, verde bosque o granate apagado) y 1 acento secundario solo para alertas/excepciones (respetando códigos funcionales si existen en el proyecto). **Prohibido** usar gradientes púrpura-cian, brillos neón, glassmorphism o fondos oscuros por defecto sin justificación.
- **Tipografía con jerarquía**: títulos claros y firmes, cuerpo legible (`16–20 px` en escena), números tabulares (`font-variant-numeric: tabular-nums`) en métricas, relojes, contadores y tablas.
- **Limpieza radical**: sin emojis decorativos, sin insignias "AI/Smart/Pro", sin marcos dobles ni sombras pesadas. Usa espacio en blanco, líneas finas de `1 px` y alineación estricta.
- **Densidad controlada**: una idea principal por slide. Máximo 3–4 puntos cortos o 1 bloque interactivo dominante.

## Salida esperada
Al crear o auditar una presentación con esta skill, entrega y mantiene sincronizados:
1. **Estructura de slides** (flujo principal, vistas ampliadas y **anexos de Q&A / Defensa**).
2. **Especificación de cada ejemplo interactivo**: variables, rango/estados, comportamiento esperado y qué revela (*causa → efecto*).
3. **Notas del expositor** con respuestas cortas y verificables a preguntas difíciles.

## Flujo de trabajo y verificación
1. Audita el material existente frente a los cuatro principios de contenido y las cuatro reglas de dirección de arte; lista brechas concretas antes de editar.
2. Estructura cada slide con **Qué / Cómo / Por qué** explícitos y etiquetas de sustento (`Hecho`, `Modelo`, `Supuesto`, `Interpretación` o `[verificar]`).
3. Diseña o refina controles interactivos donde cada control cambie una causa verificable y produzca un efecto observable.
4. Añade diapositivas de respaldo (**Anexos Q&A**) cubriendo objeciones frecuentes, excepciones, limitaciones y trade-offs.
5. Valida sintaxis, interactividad y layout sin desbordes ni solapamientos en resoluciones estándar (`1920×1080` y `1366×768`).
