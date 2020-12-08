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

    protected Node append(int data, Node current){
        if (current == null){
            return new Node(data);
        }
        if (data < current.getData()){
            current.setLeft(this.append(data, current.getLeft()));
        }else if(data > current.getData()){
            current.setRight(this.append(data, current.getRight()));
        }
        return current;
    }

### Árbol AVL

Para el caso del árbol AVL, este es un caso particular del BST en el que se mantiene un factor de balance con el fin de que puedan realizarse las búsquedas con mayor eficiencia. Este factor de balance se obtiene por medio de restarle el subárbol izquierdo al subárbol derecho.

    private int getBalance(Node n) {
        return (n == null) ? 0 : height(n.getRight()) - height(n.getLeft());
    }

Con este fin se realizan distintos tipos de rotaciones, ya sea hacia la izquierda o hacia la derecha, o rotaciones dobles hacia un mismo sentido, con el fin mantener el factor de balance entre -1 y 1. 

   protected Node append(int data, Node current) {
        if (current == null){
            return new Node(data);
        }
        if (data < current.getData()){
            current.setLeft(this.append(data, current.getLeft()));
        }else{
            current.setRight(this.append(data, current.getRight()));
        }
        return this.rebalance(current);
    }

### Árbol Splay

Al igual que el árbol AVL, este es una subversión del BST, en la cual se busca organizar el árbol en función de las inserciones, ya que se busca acercar el último nodo insertado en la raíz. Con este fin, se realizan rotaciones para mantener la cualidad del BST, las cuales son zig (derecha), zag (izquierda) y sus respectivas combinaciones. 

    public void append(int data) {
        Node y = null;
        Node temp = this.root;
        while(temp != null) {
          y = temp;
          if(data < temp.getData())
            temp = temp.getLeft();
          else
            temp = temp.getRight();
        }
        Node n = new Node(data);
        n.setParent(y);
        
        if(y == null) //newly added node is root
          this.root = new Node(data);
        else if(data < y.getData())
          y.setLeft(n);
        else
          y.setRight(n);

        this.splay(n);
    }

## Árbol B

Este tipo de árboles son una versión más específica del "n-ary tree", en el cual es un árbol que puede tener una cantidad más grande de datos por página (equivalente a un nodo) en una estructura más compleja en la que se puede tener una mayor cantidad de hijos de igual forma. Este tipo de árboles crecen de forma "invertida" por lo que el aumento de niveles es más lento que en los árboles binarios.