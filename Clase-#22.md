## Notacion Big O
Esta se utiliza para determinar la complejidad computacional de un algoritmo se denota como O() y hay varios tipos de calculos como:


#### Constante O(1)
Tiene un crecimiento constante de 1 esto para ciertas operaciones que realizan una accion fija siempre que es ejecutado el algoritmo 

#### Linear O(n)
EL loop se ejecuta n veces tiene un crecimiento lineal, depende de n.

#### Quadratic O(n^2)
es para algoritmos con una complejidad mas alta que se ejecuta n * n veces.

#### Logaritmica O(log(n))
el tiempo crece de manera mas lenta con forme n crece este se calcula con Log(n)

#### Linealritmico O(n*log(n))
Dan un buen rendimiento a la hora de tratar grandes cantidades de datos se calcula con n*Log(n)


## Arboles
Es una estructura de datos fundamental usada en la programación.
Combina las ventajas de un array ordenado con una lista enlazada, con esto logra búsquedas mas rápidas y inserción o eliminación rápida de elementos.

Este se consiste de nodos conectados por aristas, los nodos se representan con círculos y las aristas se representan con lineas que conectan los círculos.

Al igual que las listas los nodos están compuestos por datos y referencias(aristas) a otros nodos 

Hay varios tipos de arboles 
- Binarios 
- heap 
- AVL
- Splay
- B, B+, B*
- Expression
- N-ary

#### Aplicaciones 
- Implementar sistemas de archivos 
- Organizar datos que necesitan ser buscados 
- En base de datos, los datos son almacenados como arboles B o otras variantes 
- Comprensión de algoritmos
- Los compiladores los utilizan para representar expresiones sintácticas 

#### Terminología
- "Caminar" de un nodo a otro se llama "path" o "camino"
- El nodo en la parte superior del árbol se llama "root" o "raiz". Solo existe una raiz
- Cualquier nodo (excepto la raíz) tiene solo una arista hacia arriba que lo conecta con el nodo superior llamado "padre" del nodo
- Cualquier nodo puede tener una o mas lineas conectándolos a nodos inferiores a estos nodos inferiores se les llama "hijos"
- Un nodo sin hijo es llamado "leaf" o "hoja"
- Cualquier nodo puede ser considerado como la raíz de un sub-árbol, este contiene todos los nodos inferiores de la sub-raíz
- Los nodos que tienen un mismo padre se llaman hermanos
- La longitud del path es el numero de aristas en el path, hay una longitud de path 0 de cada nodo a el mismo
- La profundidad de un nodo el la longitud de path únicamente desde la raíz hasta ese nodo
- Un nodo es visitado cuando el control de un programa llega al nodo, usualmente con el propósito de obtener alguna operación en el nodo, de no ser asi el nodo no es visitado
- "Transversar" un árbol es visitar todos los nodos en un orden especifico
