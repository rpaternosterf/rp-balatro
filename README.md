# 🃏 Jokeró

Un **roguelike de póker deckbuilding** original, inspirado en el género popularizado por *Balatro*.
Mismas mecánicas que lo hacen adictivo (manos de póker, fichas × multiplicador, Jokers,
ciegas, tienda, mejoras de cartas), pero con **arte, colores y sonidos 100 % originales**.

> No contiene ni reproduce ningún asset de Balatro (sonidos, música, arte de cartas/Jokers,
> fondos). Es un juego independiente para uso personal.

## ▶️ Cómo jugar

No necesitas instalar nada. Es un único archivo:

1. Abre **`index.html`** con doble clic (se abre en tu navegador: Chrome, Firefox, Edge, Safari…).
2. Pulsa **Empezar partida**.

### Reglas
- Cada ronda tienes una **mano de 8 cartas**, **4 manos** para jugar y **3 descartes**.
- Selecciona hasta **5 cartas** y pulsa **Jugar mano** para formar una jugada de póker.
- La puntuación es **Fichas × Multiplicador**. Cada tipo de mano tiene su base, y sube de nivel
  con los **Orbes** (planetas).
- Supera el **objetivo** de la ciega antes de quedarte sin manos.
- Entre ciegas visitas la **tienda**: compra **Jokers** (modifican el puntaje), consumibles y sobres.
  El dinero que no gastas genera **interés**.
- Hay **ciegas jefe** con efectos especiales. Gana el **Ante 8** para ganar la partida.

### Atajos
- **Enter** → jugar mano · **Espacio** → descartar · botón 🔊 → silenciar.

## 🛠️ Detalles técnicos
- HTML + CSS + JavaScript puro, sin dependencias ni build.
- Audio sintetizado con la Web Audio API (sin archivos de sonido externos).
- 38 Jokers originales con efectos variados (por carta, por mano, cartas retenidas,
  al descartar, crecimiento permanente, aleatorios…).
- 23 cartas de consumo: planetas (suben niveles de mano) y tarots que mejoran o
  **transforman** tus cartas (subir valor, cambiar de palo, duplicar, destruir).
- Mejoras de carta (Oro, Acero, Cristal) y 4 efectos de ciega jefe.

¡Disfruta!
