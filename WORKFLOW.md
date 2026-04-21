# WORKFLOW — Dictado Inicial Sanrio

> Registro vivo de iteraciones. Se actualiza en cada sesión de trabajo.

---

## Iteración 1 — 2026-04-21

### Sesión
- Inicio del proyecto desde cero
- Lectura de todos los documentos de diseño
- Exploración de todos los assets disponibles

### Lo que se hizo
- Lectura y análisis de: GAME_DESIGNER_SANRIO.MD, INSTRUCCIONES.txt, PERSONALIZACIÓN_VISUAL.MD, BASE_DE_DATOS.JSON
- Inventario completo de assets (todas las carpetas)
- Creación del plan detallado en `.claude/plans/vamos-a-hacer-una-tidy-rivest.md`
- Creación de PLAN_RESUMEN.md (recuperación de contexto)
- Creación de WORKFLOW.md (este archivo)
- Creación del `index.html` completo

### Instrucciones que fueron claras
- El sistema de colores pedagógicos (A=rojo, E=amarillo, I=verde, O=azul, U=morado) estaba muy bien definido
- La mecánica de columnas (consonante + 5 vocales) era precisa
- Los casos especiales de tildes (MAMÁ, PAPÁ, LULÚ) estaban bien documentados en los ejemplos
- La estructura de carpetas de assets era explícita

### Instrucciones que generaron ambigüedad o preguntas
- El documento PERSONALIZACIÓN_VISUAL.MD menciona `buttons_menu/` pero la carpeta real se llama `BUTTON_MENUS/` — usar la carpeta real
- BOTTON_STAR_GAME.png tiene un typo ("BOTTON" en vez de "BUTTON") — usar el nombre real del archivo

### Decisiones tomadas
- Usar `touch-action: manipulation` en botones en vez de dual listeners click+touchstart (más limpio, elimina delay 300ms en móvil)
- Posicionar personajes flotantes con `pointer-events: none` — no interfieren con el juego
- 6 personajes flotantes simultáneos (de los 12 disponibles, rotación aleatoria por sesión)
- Música de fondo a volumen 0.3 para no saturar
- Delay de 400ms antes de pronunciar la palabra (deja que la UI se renderice primero)
- `speechSynthesis.cancel()` antes de cada utterance nueva para evitar cola de audio

### Entregado en esta sesión
- `index.html` — juego completo (~380 líneas CSS + ~280 líneas JS)
- `PLAN_RESUMEN.md` — recuperación de contexto
- `WORKFLOW.md` — este archivo

### Pendiente / próxima iteración
- Probar en navegador y verificar funcionamiento completo
- Ajustar tamaños responsive si hay overflow en pantallas pequeñas
- Verificar que Web Speech API pronuncia correctamente palabras con tilde
- Posible mejora: pantalla de cuenta regresiva o indicador de progreso
- Posible mejora: animación de entrada de la palabra nueva (slide-in)

---

## Plantilla para nuevas iteraciones

```
## Iteración N — YYYY-MM-DD

### Lo que se hizo
-

### Funcionó bien
-

### No funcionó / se cambió
-

### Instrucciones claras
-

### Instrucciones confusas
-

### Pendiente
-
```
