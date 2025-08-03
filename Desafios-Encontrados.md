#  Desafíos Encontrados en el Desarrollo

## 1 Implementación de sonidos en loop
Algunos sonidos, como el de caminar, no se reproducen una sola vez sino en bucle. Para manejar esto, se agregó una función en `SoundCache` que permite:
- Crear sonidos en **loop**.
- Detener sonidos en loop cuando ya no son necesarios.

---

## 2 Problemas con las colisiones del mapa y el jugador al caminar
Por una razón aún desconocida, el **collider del jugador es empujado aleatoriamente unos píxeles hacia abajo por una fracción de segundo**. Esto causa que se detecte incorrectamente como si estuviera cayendo.  
Para solucionarlo, se implementó un **contador de comprobaciones de caída** que descarta esos errores pasajeros.

---

## 3 Detección incorrecta de colisión con el suelo al caer
En ocasiones, debido a la **velocidad o dirección del personaje**, este se posicionaba algunos píxeles por debajo de la plataforma, lo que provocaba que creyera que seguía cayendo.  
 Se solucionó detectando la **plataforma objetivo**, reconociendo su **borde superior**, y añadiendo un **margen de error manual** para verificar correctamente el contacto con el suelo.

---

## 4 Teletransportaciones inesperadas
Al intentar solucionar el problema anterior, surgió otro: al detectar el suelo durante una caída, el jugador era **teletransportado incorrectamente a la parte superior de una plataforma tras colisionar lateralmente**.  
 Se resolvió asegurando que el jugador ya esté **por encima de la plataforma** antes de aplicar la corrección.

---

## 5  Implementación de la animación de ataque de fuego
La animación del ataque de fuego es **más grande** que el resto de las animaciones del jugador, lo que causaba:
- Que se **escalara incorrectamente**.
- Que el jugador se **descentrara visualmente** si se ajustaba el bound.

 Para solucionarlo:
- Se **teletransporta momentáneamente** al jugador hacia un lado, simulando que permanece en el mismo lugar.
- Se ajusta también su `collider` durante ese estado.

---

## 6  Pantalla en negro al iniciar el juego
Al cargar muchos recursos al inicio, el juego mostraba una **pantalla negra sin feedback** hasta que comenzaba.  
Se implementó:
- Un sistema de **caché de animaciones, sonidos y assets** para cargarlos todos al iniciar.
- Una `LoadingScreen` que muestra una **barra lateral de carga** basada en el progreso del `AssetManager`, mejorando la experiencia visual.
