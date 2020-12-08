## Estructuras en el juego
En Super Tree Bros, es necesario completar diversos eventos que ocurren durante la partida. Más específicamente, estos eventos son construir un árbol binario determinado. Esto es posible gracias a los tokens que caen hasta las plataformas, donde los jugadores pueden recogerlos para incrementar su puntuación. Estos tokens son de formas diferentes dependiendo de a cuál árbol pertenecen:

* **Rombo** - BST             ![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/tokens/bst(diamond)/bst3.png)
* **Cuadrado** - B Tree       ![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/tokens/b(square)/b15.png)
* **Circulo** - AVL           ![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/tokens/avl(circle)/avl1.png)
* **Triángulo** - Splay       ![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/images/tokens/splay(triangle)/splay12.png)

Si el jugador recoge un token que no pertenece al árbol que se estaba armando, pierde todo el progreso del mismo y tendrá que empezar a construirlo desde el principio.

## Árboles binarios

Este tipo de árboles se basan en una estructura en la cual cada nodo puede tener como máximo dos hijos, un hijo izquierdo y un hijo derecho. Esta definición simple de la estructura de datos puede complementarse con distintas "reglas" a la hora de incluir los nodos y rotaciones.

![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/SuperTreeBros/images/Arbol-binario.png)

### Árbol BST

Este tipo de árboles binarios consisten en la adición de una condición en la que todos los hijos izquierdos de los nodos deben de tener un valor asociado menor al de dicho nodo, mientras que para el caso de los hijos derechos siempre son mayores. La ventaja de este árbol es que las búsquedas se simplifican muchísimo, pero por esta condición el árbol tiende a desbalancearse según el orden en el que se inserten los datos.
