## PERSONALIZACIÓN VISUAL Y USO DE ASSETS

La app debe usar obligatoriamente los recursos visuales y de audio que ya existen dentro del proyecto local. No inventes gráficos nuevos si ya hay assets disponibles en las carpetas.

### Estructura de carpetas disponible
- `fondos/` → wallpapers y fondos generales del juego
- `buttons_menu/` → íconos de botones de menú
- `ICONS/` → íconos principales, incluyendo winner y repetir sonido
- `REACCIONES/` → pop ups visuales de correcto e incorrecto
- `SONIDOS/` → efectos sonoros según acción o reacción
- `PERSONAJES/` → personajes que deben aparecer en movimiento para dar dinamismo
- `PORTADA/` → logo, imágenes principales de portada y personajes de presentación

## Reglas de implementación

### 1. Fondos
- Usar imágenes desde `fondos/` como wallpaper principal del juego
- El fondo no debe tapar la legibilidad de botones ni sílabas
- Puede tener capas, blur, overlays o degradados si ayuda a leer mejor

### 2. Portada
- La pantalla inicial debe usar assets de `PORTADA/`
- Debe sentirse viva, atractiva y con bastante trabajo de CSS + JS
- El logo debe tener protagonismo
- Deben aparecer personajes abajo, como presentación del universo visual del juego
- La portada no debe ser estática: usar animaciones suaves, flotación, entrada, escalas, brillo o parallax ligero

### 3. Menús
- Usar íconos de `buttons_menu/` para los botones de navegación o acciones del menú
- Los botones deben ser grandes, claros y táctiles

### 4. Repetir palabra
- El botón de repetir palabra debe integrar iconografía desde `ICONS/`
- Debe tener feedback visual al pasar mouse o tocar
- Debe sentirse importante y muy fácil de reconocer

### 5. Correcto / incorrecto
- Usar recursos de `REACCIONES/`
- Correcto: check, ticket u otro pop up positivo
- Incorrecto: X roja flotante
- El error debe incluir vibración visual del botón incorrecto
- El acierto debe sentirse satisfactorio, limpio y claro

### 6. Sonido
- Usar sonidos desde `SONIDOS/`
- Debe haber sonidos distintos para:
  - tocar botón
  - acierto
  - error
  - completar palabra
  - celebración final
  - repetir palabra
- Los sonidos deben complementar la experiencia, no saturarla

### 7. Personajes
- Lo más importante: usar assets de `PERSONAJES/`
- Los personajes deben aparecer volando, flotando o cruzando la pantalla para dar dinamismo
- No deben interferir con la jugabilidad
- Deben sentirse como acompañantes vivos del juego
- Se pueden usar animaciones en loop lentas, entradas aleatorias, desplazamientos suaves, rebotes o apariciones laterales

### 8. Prioridad visual
La app debe sentirse:
- infantil
- premium
- viva
- dinámica
- colorida
- clara para una niña de 6 años

## Regla técnica
Antes de usar placeholders, revisar si existe un asset en estas carpetas. Si existe, usarlo. Si falta algo puntual, recién ahí usar solución visual temporal.

## Integración
Todo debe seguir funcionando en un solo `index.html`, pero el código debe quedar ordenado por bloques:
- carga de assets
- portada
- fondo
- personajes animados
- UI principal
- reacciones
- sonidos