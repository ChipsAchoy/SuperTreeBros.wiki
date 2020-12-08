## Patrones de diseño
Se utilizaron estos patrones de diseño en Super Tree Bros para poder simplificar el código y tener una mejor configuración en cada parte del código donde se utilizan.

### Singleton
El patrón de diseño Singleton permite que una clase tenga una única instancia y que proporcione un punto de acceso global a dicha instancia. Este patrón de diseño se implementó en Super Tree Bros para manejar todas las conexiones de sockets entre Java y Python. Con este método se simplifica y se entiende mucho mejor esta parte del código.

### Template Method
Este es un patrón de diseño de comportamiento, en la superclase se define un esqueleto de un algoritmo y esto permite que las subclases sobrescriban diferentes pasos del algoritmo sin cambiar su estructura original. Este patrón se utilizó para los árboles binarios, ya que estos tienen una parte parecida (imagen del token, momento de caída, colección del jugador, etc) entonces se implementa un template donde se coloca toda la información necesaria del árbol en cuestión.

## Diagrama de Clases
![](https://github.com/ChipsAchoy/SuperTreeBros/blob/master/SuperTreeBros/images/Diagrama%20de%20clases-%20Proyecto%202.png)