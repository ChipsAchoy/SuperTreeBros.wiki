# Documentación del proyecto Super Tree Bros

## Aspectos generales

Super Tree Bros es un juego de peleas en la cual los jugadores se empujan fuera de las plataformas mientras completan eventos durante un periodo de tiempo. El objetivo es construir un árbol binario utilizando las piezas que caen hacia las plataformas, para construir el árbol deseado. También se cuentan con poderes, los cuales ayudan a construir árboles mejor y más rápido, o bien para destruir los árboles de otros jugadores. Este proyecto fue desarrollado tanto en Python (Juego Principal) y Java (Árboles Binarios).

## Inicio
El juego comienza por elegir cuántos jugadores van a jugar en la partida. Después se pasa hacia la selección de personajes, donde los jugadores pueden elegir su personaje favorito. Y luego, se pasa a la pantalla de juego, donde los jugadores pelean por obtener la mayor cantidad de puntos.

## Objetivo del juego
En Super Tree Bros, el objetivo del juego es completar la mayor cantidad de eventos posibles, propuestos durante la partida. Estos eventos involucran armar lo que es conocido en el mundo de las estructuras de datos jerárquicas, un **árbol de un tipo específico**, los cuales pueden ser armados mediante **tokens** que caen del cielo. Los jugadores deben armar la mayor cantidad de árboles posible, o bien, armar el árbol con más nodos posibles, antes de que acabe el tiempo. Gana el jugador que haya conseguido la mayor cantidad de eventos, o en caso de empate, la mayor cantidad de nodos. Los jugadores pueden perder si no consiguen la cantidad de eventos mayor, o bien, si pierden todas las vidas de su personaje.

## Personajes
Existen varios tipos de personajes en el juego, los cuales se pueden elegir por los jugadores, incluso se puede repetir el mismo personaje con varios jugadores. Cada personaje tiene características diferentes, que se detallan a continuación:

**Jack**

![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/sprites/Jack/jack_splash.png)

Jack tiene el salto aumentado, logrando saltar de la plataforma izquierda a la plataforma derecha de un único salto.

**Justin**

![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/sprites/Justin/justin_splash.png)

Justin es el más lento, con salto y velocidad reducido, pero tiene mayor fuerza que todos, logrando empujar a los oponentes con relativa facilidad. Además, tiene una resistencia bastante alta, lo cual hace muy difícil tirarlo de la plataforma.

**Jan**

![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/sprites/Jan/jan_splash.bmp)

Jan tiene la velocidad más alta del juego, permitiendo que coleccione los tokens de sus árboles más rápidamente.

**LouisEX y Firzen**

![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/sprites/LouisX/louisEX_splash.png)
![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/sprites/Firzen/firzen_splash.png)

Tanto LouisEX como Firzen son los más balanceados del juego, con una velocidad, salto y empuje normal, comparado con el resto de personajes.

### Marcos de personajes
Cada personaje tiene su propio marco, donde se puede ver los challenges completados, vidas restantes y su power-up disponible.

![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/sprites/Justin/justin_frame.png)

Se colocó un cuadro blanco encima de cada marco, para colocar el nombre del jugador al cual pertenece el personaje que se maneja (Player1, Player2).
## Power-Ups
Estos poderes aparecen en el juego de forma aleatoria. Los jugadores pueden recogerlos para ser más resistentes a los empujes o salvarse de una caída. Los poderes se detallan a continuación:
### Force-Push
Este poder incrementa la capacidad de empuje del personaje, lo cual ayuda a lanzar más fácilmente a los otros personajes.
![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/power_icons/forcepush.png)

### Jump
Este poder le ofrece al jugador una segunda oportunidad. Al ser activado, el jugador obtiene un salto potenciado que se puede activar en el aire. Este puede salvar al jugador de una caída al vacío y devolverlo al juego.
![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/power_icons/jump.png)

### Shield
Este poder da resistencia al personaje que lo obtenga. Al utilizarse, el personaje no puede ser empujado por otros personajes hasta que se termine el efecto.
![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/power_icons/shield.png)


El manejo de este proyeto en Azure DevOps se puede observar aquí: https://dev.azure.com/ChipsAchoy/Super%20Tree%20Bros