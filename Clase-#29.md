## Algoritmo de Floyd
Este algoritmo se encarga de buscar el camino más corto entre 2 nodos la diferencia es que este se ejecuta de cada nodo a cada nodo, es un poco más eficiente pero sigue siendo costoso computacionalmente 

Representa el grafo como una matriz de pesos donde si el arco(arista) existe se coloca el peso de esta, si no existe el arco se coloca un símbolo de infinito y la diagonal de la matriz es 0 

Determina una nueva matriz "D" de n*n elementos, donde D[i,j] es el menor camino de v[i] a v[j] 

Se genera una matriz "Q" que es el resultado de la ejecución

## Algoritmos de minimal spanning tree

Este algoritmo busca evitar los ciclos en un grafo desactivando las aristas innecesarias. Un grafo no dirigido tiene el mismo arco de "A" a "B" que el de "B" a "A". Se busca que sea un grafo "conectado"

Un minimal spanning tree es un subset de un grafo que cubre todos los vértices donde las aristas es la suma de los pesos mínimos 
### Características 
- Un árbol es un subset de un grafo conectado y no tiene ciclos 
- Tiene n vértices y n-1 aristas 
- Solo hay un camino entre 2 vértices 
- Si se inserta una arista aparece un ciclo 
- Si todos los vértices están en el árbol, entonces es un árbol conectado 

Para calcular hacer el calculo y desactivar las aristas innecesarias de puede utilizar el algoritmo de Prim o el algoritmo de Kruskal.