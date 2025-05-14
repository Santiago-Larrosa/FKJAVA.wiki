# Propuesta de proyecto Furnace Knight Dungeon (JAVA)
# 1 INTRODUCCIÓN
## 1.1 Objetivo
El objetivo del trabajo es desarrollar un videojuego en red de plataformas roguelike en 2D para PC, inspirado en el estilo
y mecánicas de juegos como Noita, Dead Cells, entre otros que son juegos de combate en 2d con desplazamiento
lateral con niveles que se dividen en mazmorras generadas proceduralmente o con plantillas definidas previamente.
Este videojuego será programado en Java, utilizando la versión 8, e integrará el framework LibGdx en su versión
1.13.1.2.
El propósito del proyecto es adquirir habilidades de investigación y aprendizaje autónomo, aplicando los conocimientos
adquiridos en la materia para desarrollar un videojuego completo. A través de este proyecto, se espera poder explorar y
dominar el uso de LibGdx, una herramienta clave para el desarrollo de juegos en Java.
Se desea lograr que, al finalizar el proyecto, se cumplan todos los objetivos propuestos, resultando en un videojuego en
red funcional y atractivo. Este proyecto me permitirá aplicar de manera práctica los conocimientos de programación
vistos en la materia, desarrollo en red y diseño de juegos, fomentando tanto la creatividad como las habilidades
técnicas.
## 1.2 Alcance
El alcance del proyecto "Furnace Knight Dungeons" involucra la creación del juego utilizando las tecnologías mencionadas, incluyendo tanto la versión de un jugador como la versión multijugador (en red). En términos de contenido y funcionalidades, el alcance se define de la siguiente manera:
### Alcance Deseable:
El alcance ideal del proyecto es poder crear 3 instancias distintas de la aventura por decirlo de algún modo, a lo que me refiero es que las mazmorras o niveles junto con sus enemigos y jefes finales cambiarán de apariencia y dificultad en cuanto más se avance, dividiéndose idealmente en tres zonas claras.   
En el juego existirán tres tipos de “personajes” con los que se podrá interactuar dividiéndose en:
Enemigos Básicos: estos son aquellos que se encuentran en las mazmorras normales y que tendrás que enfrentar para avanzar en la aventura y obtener Xp, que a la vez se dividen en tres:

1-1) *Enemigos voladores*: son enemigos de mayor tamaño y los que más daño generan, pero serán algo más lentos para nivelar sus otros atributos.

1-2) *Enemigos terrestres medianos*: son enemigos con un tamaño similar al jugador que se mueven en tierra que tienen menos vida y daño que sus contrapartes voladoras, pero que son más rápidos y agresivos. 

1-3) *Enemigos terrestres pequeños*: son enemigos muy débiles cuya única fortaleza es su tamaño reducido que les permite pasar desapercibidos ante el jugador.

Jefe o Boss: estos aparecerán en una mazmorra diferente sin enemigos ordinarios donde al derrotarlos tendrás una gran recompensa en Xp y que te permitirán avanzar al siguiente nivel de la mazmorra. Estos tendrán un set de movimientos personalizado.

“Totem”: este será el dispositivo/lugar que te permitirá aumentar tus atributos, ya sea fuerza, velocidad, vida, etc. a cambio de los puntos de nivel obtenidos por avanzar de nivel con los puntos de Xp
El jugador contará con su espada que será la única arma física que podrá tener el jugador y que aumentará el daño en cuanto el jugador aumenta su daño. Por otro lado tendra un ataque a distancia que sera un rayo de fuego que salgo del jugador que se recargue cada tanto y que esa carga se vea representada en una gema que cambia de color al costado de la pantalla.
### Alcance Mínimo:
El alcance mínimo se diferencian únicamente en la cantidad de niveles que se podrán crear, donde lo mínimo será uno solo que cuente con tres enemigos distintos y un jefe final.  El alcance final del proyecto se verá limitado por lo que me tome el crear todas las animaciones ya que es probable que muchos enemigos reutilicen código entres si.
# 2 Temas a investigar
## Bibliotecas y Frameworks Específicos para Desarrollo de Juegos
*LibGdx*: Investigar cómo utilizar el framework LibGdx para desarrollar el juego. Esto incluye entender su arquitectura, las herramientas que proporciona para la creación de gráficos 2D, manejo de eventos y más.

## Assets para su Utilización en el Proyecto
*Gráficos y Sprites*: Serán creados por mi mismo y dispuestos en un spritesheet en caso de que sea una animación.
Animaciones: Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.


## Música y Efectos Sonoros
*Bancos de Sonido*: Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.
*Integración de Sonido en LibGdx*: Investigar cómo incorporar y manejar música y efectos sonoros dentro del juego usando LibGdx.	


## Gestión del Proyecto
*Control de versiones*: Aprender a usar sistemas de control de versiones como Git para gestionar el código fuente del proyecto.

