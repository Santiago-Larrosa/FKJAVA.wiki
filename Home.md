# Propuesta de proyecto Furnace Knight Dungeon (JAVA)
# 1 INTRODUCCIÓN
## 1.1 Objetivo
El objetivo del trabajo es desarrollar un videojuego en red de plataformas roguelike en 2D para PC, inspirado en el estilo
y mecánicas de juegos como Noita, Dead Cells, entre otros que son juegos de combate en 2d con desplazamiento
lateral con niveles que se dividen en mazmorras generadas proceduralmente o con plantillas definidas previamente.
Este videojuego será programado en Java, utilizando la versión 17.0.14, e integrará el framework LibGdx en su versión

<div align="center">

  <img src="https://github.com/user-attachments/assets/45a59a32-d93d-4c7e-a83d-68a68c979f08" alt="wiki1" width="400" />

  <p><strong>Figura 1</strong>. Imagen del juego Dead Cells</p>

  <p><a href="https://www.youtube.com/watch?v=szxa_0hNjnI&ab_channel=MAFIUS"><strong>Resumen del juego Dead Cells</strong></a></p>

</div>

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

# 3 Descripción de la propuesta
## Concepto y Trama del Juego
El juego se llama "Furnace Knight Dungeon". El juego tratará de un horno que fue poseído por el espíritu de un volcán apagado que fue tomado por un grupo de bestias que ahora lo habitan, es por eso que ahora el se enfrentará a estos seres para llegar a la base del volcán y activarlo con la gema que lleva colgado del cuello.
<div align="center">

  <img src="https://github.com/user-attachments/assets/8803bcfe-8880-44be-a3dd-c295d5549a24" alt="wiki1" width="400" />

  <p><strong>Figura 2</strong>. Portada de ejemplo de un juego viejo que hice el año pasado (no va a ser la final)</p>

</div>

## Vista y Aspecto Gráfico
"Furnace Knight Dungeon" se trata de un juego 2d con desplazamiento lateral con un estilo en un punto similar hollow knight.
Controles del Juego
* Movimiento: Las teclas de flechas (← y →) o las teclas A y D para mover al personaje en las dos direcciones del eje x, el espacio servirá para saltar.
* Interacción: las interacciones con la interfaz de usuario fuera del juego serán utilizadas con el mouse.
* Ataque: La tecla X será utilizada para atacar con la espada y la Z para usar el rayo.
* Menú de Pausa: La tecla Esc abre el menú de pausa, permitiendo acceder a opciones de configuración, o abandonar la mazmorra, etc.

## Mecánicas de Juego
* Ataques con espada: Los ataques con espada serán dos, los que se hacen en tierra que te permite atacar al enemigo que está enfrente, pero si ataca estando en el aire calculara una línea hacia abajo de 45° y empezará a girar sobre sí mismo para golpear a los enemigos.
<div align="center">

  <img src="https://github.com/user-attachments/assets/8315ba95-ebc5-46b7-bce6-81faf0fbacb1" alt="wiki1" width="400" />

  <p><strong>Figura 3</strong>. Boceto de demostración sobre combate.</p>

</div>

* Ataque con rayo: este rayo saldrá del personaje  con la letra Z y tendrá un cooldown que se marque con cargador en la esquina superior derecha.
<div align="center">

  <img src="https://github.com/user-attachments/assets/a3ef9238-70d2-4db4-a512-f7bedd8d40ea" alt="wiki1" width="400" />

  <p><strong>Figura 4</strong>. Boceto de demostración sobre el accionar del rayo.</p>

</div>

* Exploración: Durante el gameplay se irá avanzando en mazmorras aleatorias con sus respectivos enemigos y no se podrá avanzar hasta haber matado a todos.
* Multijugador: Los jugadores pueden compartir la partida, y aparecer en la pantalla del otro jugador y para poder diferenciarse van a tener diferencias y dependiendo del tiempo que tenga le voy a cambiar el color o solo lo voy a oscurecer. En cuanto al juego, si en el jurgo uno muere el otro muere también.  
<div align="center">

  <img src="https://github.com/user-attachments/assets/635b3bc8-1b31-425e-949f-8b24113aaffd" alt="wiki1" width="400" />

  <p><strong>Figura 5</strong>.  Boceto de demostración sobre el funcionamiento del segundo jugador.</p>

</div>

## Objetivos
* El objetivo final es vencer al último jefe en una sola partida y para lograrlo se tendrá que ir mejorando el personaje, para eso debe matar muchos enemigos volviendo a jugar una y otra vez. Esto último se hará a través del tótem.
## Diseño de Niveles y Mapas
* El juego se divide en mazmorras o niveles que a la vez estos se les aumentan su dificultad en cuanto más avanza y eso se verá reflejado en el diseño de los fondos que denotan la profundidad del escenario, lo que muestra qué tan cerca está de la base del volcán. 
## Personajes y elementos del juego:
### Personajes
* Personajes Jugables: Los jugadores solo serán el protagonista del juego y no podrán elegir a otro.

<div align="center">

  <img src="https://github.com/user-attachments/assets/2b49db82-5014-4b2e-a04a-4db24c114e7c" alt="wiki1" width="400" />

  <p><strong>Figura 6</strong>.  Personaje protagonista.</p>

</div>

### Personajes no jugables (PNJs)
* Enemmigos Basicos.

<div align="center">

  <img src="https://github.com/user-attachments/assets/5b70caa8-8412-4efc-9a00-c6abd92db68f" alt="wiki1" width="400" />

  <p><strong>Figura 7</strong>.  Ejemplo de trío de enemigos.</p>

</div>

* Jefe Fi

<div align="center">

  <img src="https://github.com/user-attachments/assets/9fc16854-1916-4df5-82f2-16b2ada35546" alt="wiki1" width="400" />

  <p><strong>Figura 8</strong>.  Ejemplo genérico de un boss.</p>

</div>


# 4 Multijugador
## Descripción General
La funcionalidad multijugador en "Furnace Knight Dungeon" permitirá a los jugadores conectarse y jugar juntos en tiempo real a través de una red. Este modo fomenta la colaboración y el trabajo en equipo, pero si no colaboran perderán ambos sin importar que el otro tenga la vida al completo.
## Modos de Juego:
* Single player: es más difícil jugar solo, pero solo debe preocuparse de su vida.
* Multi player: es más fácil pero se deben cuidar entre sí.
# 5 Aportes
Aunque “Furnace Knight Dungeon” es bastante similar a muchos ya existentes aporta una nueva historia y objetivo que no se vio en otros juegos y además tengo la habilidad de disparar el rayo. Por otro lado esta mi personaje original junto a los enemigos originales de mi juego. 

# 6 Decisiones de Diseño

- La vida de los enemigos y del jugador **no se muestra** intencionalmente. Esto permite que el jugador **perciba de forma natural el aumento de dificultad**, notando que los enemigos se vuelven más difíciles de derrotar.
- Está activado un **debug temporal** que muestra la `collisionBox` y la `damageBox` para facilitar el desarrollo y pruebas.


# 7 Mecánicas Implementadas

## Ataques del Jugador

**En Tierra:**
- Presionar `X` para realizar un ataque cuerpo a cuerpo con espada.
- Presionar `Z` para lanzar un ataque a distancia con fuego.

**En el Aire:**
- Presionar `X` para realizar un ataque giratorio con la espada.

## Ataques del Enemigo

- Los enemigos atacan **únicamente cuando están en el suelo**.
- Respetan un tiempo de reutilización (**cooldown**) y atacan **solo si están cerca del jugador**.

<div align="center">



</div>