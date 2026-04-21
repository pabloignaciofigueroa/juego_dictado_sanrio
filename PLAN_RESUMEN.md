# PLAN RESUMEN — Dictado Inicial Sanrio

> Archivo de recuperación de contexto. Si los tokens se acaban mid-ejecución, leer esto primero.

## ¿Qué estamos construyendo?
Un solo archivo `index.html` — juego educativo de dictado de sílabas para niños de 6 años, temática Sanrio.

## Estado del proyecto
- [ ] `index.html` — juego completo
- [ ] `PLAN_RESUMEN.md` — este archivo
- [ ] `WORKFLOW.md` — registro de iteraciones

## Mecánica del juego
1. Portada animada → click PLAY → pantalla juego
2. Se pronuncia una palabra con Web Speech API (`lang: 'es-ES'`)
3. El niño ve 2 recuadros (sílaba 1 / sílaba 2) y 2 columnas de 5 botones
4. Cada columna = familia de la consonante con las 5 vocales (ej: LA LE LI LO LU)
5. Click correcto → recuadro se rellena con color de vocal, columna se bloquea
6. Click incorrecto → botón tiembla, X roja, sin penalización
7. Ambas sílabas correctas → confetti + estrella + avance automático (1.2s)
8. Loop infinito de 30 palabras (Fisher-Yates shuffle, al agotar se baraja de nuevo)

## Regla de colores (PEDAGÓGICA — NUNCA CAMBIAR)
- A → Rojo `#FF4757`
- E → Amarillo `#FFC312`
- I → Verde `#2ED573`
- O → Azul `#1E90FF`
- U → Morado `#A55EEA`

## Assets disponibles (carpetas relativas a index.html)
- `FONDOS/wallpaper.jpg` — fondo general
- `PORTADA/logo_portada.png` — logo portada (flotante)
- `PORTADA/personajes_portada.png` — personajes base portada
- `BUTTON_MENUS/BUTTON_PLAY.png` — botón jugar
- `ICONS/ICON_VOLUMEN.png` — botón REPETIR
- `ICONS/ICON_ESTRELLA.png` — popup estrella al completar
- `REACCIONES/REACCIONES_CORRECTO.png` — feedback correcto
- `REACCIONES/REACCIONES_FALLO.png` — feedback error
- `PERSONAJES/*.png` — 12 personajes Sanrio flotantes animados
- `SONIDOS/BUTTON_PRESS.mp3` — click botón
- `SONIDOS/CLEAR.mp3` — acierto sílaba
- `SONIDOS/ERROR.mp3` — error
- `SONIDOS/GAME_MUSIC.mp3` — música fondo loop (vol 0.3)
- `SONIDOS/LEVEL_PASSED.mp3` — palabra completada

## Función clave: generación de familia de sílabas
```js
// Dada "MÁ" → genera [MA→"MÁ", ME, MI, MO, MU]
// Dada "LU" → genera [LA, LE, LI, LO, LU]
function generateFamily(correctSyl) {
  const cons = correctSyl[0]; // L, M o P
  const baseVowel = { 'Á':'A','É':'E','Í':'I','Ó':'O','Ú':'U' }[correctSyl[1]] || correctSyl[1];
  return ['A','E','I','O','U'].map(v => v === baseVowel ? correctSyl : cons + v);
}
```

## Casos especiales
- PAPA (id 22): silabas ["PA","PA"] — ambas columnas tienen "PA" como correcto, funcionamiento independiente
- PAPÁ (id 23): silabas ["PA","PÁ"] — col1 correcto "PA" (sin acento), col2 correcto "PÁ" (con acento)
- LULÚ (id 19): silabas ["LU","LÚ"] — col1 "LU", col2 "LÚ" (preservar tilde)
- Audio DEBE iniciarse en user gesture (click PLAY), no antes

## Si se interrumpe la sesión
1. Leer este archivo
2. Leer `WORKFLOW.md` para ver estado actual
3. Leer el `index.html` existente para continuar donde se quedó
