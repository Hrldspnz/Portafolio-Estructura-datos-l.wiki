## Grafos 
Son estructuras de datos con muchas aplicaciones.Un grafo son grupos juntos física o conceptualmente, compuesto por  vértices y aristas. Un grafo se denota como G = {V,A} donde V = vértices o nodos y A = aristas

Un gafo no dirigido puede ir en ambas direcciones y el dirigido solo va en una dirección definida.

Una arista o nodo puede tener un peso asociado denotado como una magnitud asociada con la relación. Estos grafos con peso en las aristas se llaman grafos de ponderado. El peso puede estar definido por  diferentes parámetros y tener varios tipos donde se le pueden asignar como atributos para identificarlo con mayor facilidad. 

El grado del vértice "v" en un grafo no dirigido es el numero de aristas que tiene, en un grado dirigido el grado de salida son las aristas que salen de el.

Un camino es una ruta para llegar de un elemento a otro, es decir, los nodos que debe recorrer. Si de un nodo A a un nodo B no se repite ningún nodo se denomina como "camino simple". Un "uniciclo" es un camino simple que comienza y termina en el mismo nodo.

Un "DAG" (Directed acyclic graph) es un grafo sin ciclos. Un grafo es conectado si hay un camino entre cualquier par de nodos que lo componen, uno fuertemente conectado si es conectado y es dirigido.

Se puede representar con matrices o listas enlazadas, una lista adyacente es una lista enlazada donde cada elemento es un nodo y contiene una lista de sus relaciones. 

Atravesar un grafo es visitar todos los nodos iniciando en un nodo especifico.

Existen algoritmos para encontrar la ruta mas corta entre 2 nodos como en de dijkstra, Floyd, entre otros.
