# 🃏 Jokeró

Un **roguelike de póker deckbuilding** original, inspirado en el género popularizado por *Balatro*.
Mismas mecánicas que lo hacen adictivo (manos de póker, fichas × multiplicador, Jokers,
ciegas, tienda, mejoras de cartas), pero con **arte y sonidos originales** (la fuente es de terceros, ver Créditos).

> No contiene ni reproduce ningún asset de Balatro (sonidos, música, arte de cartas/Jokers,
> fondos). Es un juego independiente para uso personal.

## ▶️ Cómo jugar

No necesitas instalar nada. Es un único archivo:

1. Abre **`index.html`** con doble clic (se abre en tu navegador: Chrome, Firefox, Edge, Safari…).
2. Pulsa **Jugar** y elige mazo.

### Reglas
- Cada ronda tienes una **mano de 8 cartas**, **4 manos** para jugar y **3 descartes** (el mazo
  puede cambiarlo).
- Selecciona hasta **5 cartas**, con clics o arrastrando el ratón por encima, y pulsa **Jugar mano** para formar una jugada de póker.
- La puntuación es **Fichas × Multiplicador**. Cada tipo de mano tiene su base, y sube de nivel
  con los **Planetas**.
- Supera el **objetivo** de la ciega antes de quedarte sin manos.
- Entre ciegas visitas la **tienda**: compra **Jokers** (modifican el puntaje), consumibles y sobres.
  El dinero que no gastas genera **interés**.
- Hay **ciegas jefe** con efectos especiales. Gana el **Ante 8** para ganar la partida.

### Mazos
Hay **15 mazos**, cada uno con su ventaja (o su reto). Se desbloquean en orden: ganar una partida
con uno abre el siguiente.

### Saltar ciegas
Antes de cada ciega ves las **tres del ante**. La pequeña y la grande se pueden **saltar**: te quedas
sin su premio y sin tienda, pero ganas la **etiqueta** que se muestra (21 distintas: sobres gratis,
dinero, Jokers, niveles, otro jefe…). Las que tienes guardadas aparecen encima del mazo.

### Atajos
- **Enter** → jugar mano · **Espacio** → descartar · **M** → silenciar · **Esc** → cerrar ventana.
- **Opciones** (en la portada o junto al altavoz): volumen de música y de efectos, velocidad de las
  animaciones, idioma (**español / inglés**), ayuda y vuelta al menú principal.

### Perfil y colección
- **Perfil** (abajo a la derecha en la portada): nombre, progreso, colección, retos, Jokers con
  pegatina y victorias. El progreso es la media de colección, retos y pegatinas.
- **Colección**: Jokers, planetas, tarots, espectrales, vales y jefes. Cada uno se descubre al
  conseguirlo (o, en los jefes, al enfrentarte a él) en una partida.
- **Retos**: 12 objetivos, como puntuar 100.000 con una mano o superar un jefe sin descartar.
- **Pegatinas**: al ganar una partida, los Jokers que tengas en ese momento reciben la suya.
- Perfil, opciones y **partida en curso** se guardan solos en el navegador. Al volver a abrir el juego,
  pulsa **Continuar**. Si cierras a mitad de una mano, esa mano ya cuenta como jugada.
- En la tienda puedes **vender** Jokers y consumibles con la etiqueta roja de su esquina.

## 🛠️ Detalles técnicos
- HTML + CSS + JavaScript puro, sin dependencias ni build.
- Audio sintetizado con la Web Audio API (sin archivos de sonido externos): efectos y una banda
  sonora propia con temas de mesa, tienda y jefe (`SONGS`), que cambian según la escena.
- Fondo líquido con WebGL (y una versión 2D si no hay GPU), y fuego calculado en canvas (`FLAME`).
- Textos en español en el código; `EN` contiene la traducción al inglés.
- Animaciones con la Web Animations API y partículas en canvas (`FX`). Respeta la opción del
  sistema de reducir movimiento.
- 40 Jokers originales con efectos variados (por carta, por mano, cartas retenidas,
  al descartar, crecimiento permanente, aleatorios, sinergias con ediciones/sellos…).
- Cartas de consumo: planetas (suben niveles de mano) y tarots que mejoran o
  **transforman** tus cartas (subir valor, cambiar de palo, duplicar, destruir).
- **Cartas Espectrales** (8): añaden ediciones y sellos a tus cartas, o crean cartas nuevas.
- **Ediciones** (Foil, Holográfico, Policromático) para cartas y Jokers.
- **Sellos** de carta: Rojo (se puntúa 2 veces), Dorado (+$3) y Azul (+40 fichas si lo retienes).
- Mejoras de carta (Oro, Acero, Cristal).
- **Vales** en la tienda: mejoras permanentes (+tamaño de mano, +manos, +descartes, interés…).
- **9 efectos de ciega jefe** distintos.
- Todos los iconos son dibujos SVG propios incluidos en el archivo (`JOKER_ART`, `CONS_ART`,
  `MISC_ART`, `BACK_ART`, `TAG_ART` e `ICON_ART`).

## Créditos
- Fuente de los textos: **m6x11**, de Daniel Linssen (<https://managore.itch.io/m6x11>).

¡Disfruta!
