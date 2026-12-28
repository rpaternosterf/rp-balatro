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
- Hay **30 ciegas jefe** con efectos especiales: anulan palos, tapan cartas, cobran dinero, apagan Jokers…
  Algunas solo salen a partir de cierto ante, y 4 son **jefes finales** que solo aparecen en el Ante 8.
- Gana el **Ante 8** para ganar la partida.

### Mazos
Hay **15 mazos**, cada uno con su ventaja (o su reto). Se desbloquean en orden: ganar una partida
con uno abre el siguiente.

### Desafíos
Al pulsar **Jugar** hay una pestaña con **20 desafíos**: partidas con reglas especiales (solo jefes, sin
Jokers, una sola mano por ronda, precios que suben…). Están todos abiertos desde el principio. No
desbloquean mazos, pero cuentan para el perfil. En una partida, sus reglas se ven en el **Menú**.

### Saltar ciegas
Antes de cada ciega ves las **tres del ante**. La pequeña y la grande se pueden **saltar**: te quedas
sin su premio y sin tienda, pero ganas la **etiqueta** que se muestra (22 distintas: sobres gratis,
dinero, Jokers, niveles, otro jefe…). Las que tienes guardadas aparecen encima del mazo.

### Atajos
- **Enter** → jugar mano · **Espacio** → descartar · **M** → silenciar · **D** → ver el mazo ·
  **Esc** → cerrar ventana o abrir el menú.
- **Opciones** (en la portada o junto al altavoz): volumen de música y de efectos, velocidad de las
  animaciones, idioma (**español / inglés**), ayuda y vuelta al menú principal.

### Durante la partida
Arriba a la derecha hay siempre dos botones, también en la tienda:
- **Mazo**: todas tus cartas por palo y valor. En una ronda, las que ya han salido se ven apagadas.
- **Menú**: continuar, opciones, **salir al menú principal** (la partida se guarda) o **abandonarla**.

Los Jokers se **reordenan arrastrándolos**: actúan de izquierda a derecha y el Camaleón copia al de su derecha.

### Perfil y colección
- **Perfil** (abajo a la derecha en la portada): nombre, progreso, colección, retos, desafíos, Jokers
  con pegatina y victorias. El progreso es la media de colección, retos, desafíos y pegatinas.
- **Colección**: Jokers, planetas, tarots, espectrales, vales y jefes. Cada uno se descubre al
  conseguirlo (o, en los jefes, al enfrentarte a él) en una partida.
- **Retos**: 54 objetivos, como puntuar 100.000 con una mano o superar un jefe sin descartar.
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
- **100 Jokers** originales con efectos variados (por carta, por mano, cartas retenidas,
  al descartar, crecimiento permanente, aleatorios, copiar o destruir cartas, echar a un jefe…).
- Cartas de consumo: planetas (suben niveles de mano) y **26 tarots** que mejoran o
  **transforman** tus cartas (subir valor, cambiar de palo, duplicar, destruir), crean otras cartas o dan dinero.
  También salen en el **Sobre de Tarots**.
- **Cartas Espectrales** (9): añaden ediciones y sellos a tus cartas, o crean cartas nuevas.
- **Ediciones** (Foil, Holográfico, Policromático) para cartas y Jokers, y **Negativo** solo para
  Jokers: da +1 hueco.
- **Sellos** de carta: Rojo (se puntúa 2 veces), Dorado (+$3) y Azul (+40 fichas si lo retienes).
- **8 mejoras de carta**: Oro, Acero, Cristal, Arcoíris (vale por cualquier palo), Mármol, Amuleto, Brasa e Imán.
- **20 vales** en la tienda: mejoras permanentes (+tamaño de mano, +manos, descuentos, huecos…). La mitad
  son de segundo nivel y solo salen si ya tienes el primero.
- **30 efectos de ciega jefe** distintos (`BOSS_EFFECTS`) y **20 desafíos** (`CHALLENGES`).
- Todos los iconos son dibujos SVG propios incluidos en el archivo (`JOKER_ART`, `CONS_ART`,
  `MISC_ART`, `BACK_ART`, `TAG_ART` e `ICON_ART`).

## Créditos
- Fuente de los textos: **m6x11**, de Daniel Linssen (<https://managore.itch.io/m6x11>).

¡Disfruta!
