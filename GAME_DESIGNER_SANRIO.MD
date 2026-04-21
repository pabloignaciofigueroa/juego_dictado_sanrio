Actúa como un desarrollador frontend senior especializado en juegos educativos infantiles.

Quiero que construyas una app web local en **un solo archivo `index.html`** para un juego de **dictado inicial** para niños de 6 años, 1° básico.

## Objetivo
La app debe decir una palabra en voz sintética, y el niño debe reconstruirla eligiendo sus **2 sílabas** correctas desde 2 columnas de botones.

## Base de datos
Usa esta base JSON como fuente de palabras. Las palabras deben salir en orden aleatorio, con lógica de juego infinito:
- mezclar toda la base
- recorrer palabra por palabra
- cuando termine la base, volver a mezclar
- seguir indefinidamente

```json
{
  "proyecto": "Dictado Inicial",
  "consonantes": ["L", "M", "P"],
  "total_palabras": 30,
  "palabras": [
    { "id": 1, "palabra": "MAMÁ", "silabas": ["MA", "MÁ"], "nivel": 1 },
    { "id": 2, "palabra": "MIMO", "silabas": ["MI", "MO"], "nivel": 1 },
    { "id": 3, "palabra": "LIMA", "silabas": ["LI", "MA"], "nivel": 1 },
    { "id": 4, "palabra": "LOMA", "silabas": ["LO", "MA"], "nivel": 1 },
    { "id": 5, "palabra": "MALA", "silabas": ["MA", "LA"], "nivel": 1 },
    { "id": 6, "palabra": "MALO", "silabas": ["MA", "LO"], "nivel": 1 },
    { "id": 7, "palabra": "LOMO", "silabas": ["LO", "MO"], "nivel": 1 },
    { "id": 8, "palabra": "MULA", "silabas": ["MU", "LA"], "nivel": 1 },
    { "id": 9, "palabra": "MIMA", "silabas": ["MI", "MA"], "nivel": 1 },
    { "id": 10, "palabra": "LAME", "silabas": ["LA", "ME"], "nivel": 1 },
    { "id": 11, "palabra": "LILA", "silabas": ["LI", "LA"], "nivel": 1 },
    { "id": 12, "palabra": "MEMO", "silabas": ["ME", "MO"], "nivel": 1 },
    { "id": 13, "palabra": "MOLA", "silabas": ["MO", "LA"], "nivel": 1 },
    { "id": 14, "palabra": "MOLE", "silabas": ["MO", "LE"], "nivel": 1 },
    { "id": 15, "palabra": "LUMA", "silabas": ["LU", "MA"], "nivel": 1 },
    { "id": 16, "palabra": "LIMO", "silabas": ["LI", "MO"], "nivel": 1 },
    { "id": 17, "palabra": "LAMA", "silabas": ["LA", "MA"], "nivel": 1 },
    { "id": 18, "palabra": "MAMI", "silabas": ["MA", "MI"], "nivel": 1 },
    { "id": 19, "palabra": "LULÚ", "silabas": ["LU", "LÚ"], "nivel": 1 },
    { "id": 20, "palabra": "LELO", "silabas": ["LE", "LO"], "nivel": 1 },
    { "id": 21, "palabra": "LOLA", "silabas": ["LO", "LA"], "nivel": 1 },
    { "id": 22, "palabra": "PAPA", "silabas": ["PA", "PA"], "nivel": 1 },
    { "id": 23, "palabra": "PAPÁ", "silabas": ["PA", "PÁ"], "nivel": 1 },
    { "id": 24, "palabra": "MAPA", "silabas": ["MA", "PA"], "nivel": 1 },
    { "id": 25, "palabra": "LUPA", "silabas": ["LU", "PA"], "nivel": 1 },
    { "id": 26, "palabra": "PILA", "silabas": ["PI", "LA"], "nivel": 1 },
    { "id": 27, "palabra": "PALO", "silabas": ["PA", "LO"], "nivel": 1 },
    { "id": 28, "palabra": "PUMA", "silabas": ["PU", "MA"], "nivel": 1 },
    { "id": 29, "palabra": "PIPA", "silabas": ["PI", "PA"], "nivel": 1 },
    { "id": 30, "palabra": "PELO", "silabas": ["PE", "LO"], "nivel": 1 }
  ]
}