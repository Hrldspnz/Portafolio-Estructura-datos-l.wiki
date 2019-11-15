# Para la clase #23 se realiza una actividad para el análisis de los arboles 

# Clase #24

## Arboles binarios 
Es un tipo de árbol en el cual cada nodo puede tener únicamente 2 hijos, el hijo izquierdo y el hijo derecho, el hijo derecho es menor al padre y el derecho es mayor al padre.

Se puede implementar con listas enlazadas o matrices 

El problema que tiene es que el árbol puede estar des balanceado 

#### Borrar un elemento 
Para el caso de una hoja no hay problema simplemente se elimina, pero si no es una hoja se elimina y en su lugar se pone el nodo mayor de el lado izquierdo o el nodo menor de la derecha

## AVL
Es un árbol binario pero este esta balanceado 

La altura es del nivel máximo mas uno, un árbol nulo tiene altura 0

Para su factor de balance se calcula con la altura del izquierdo menos la altura del derecho o al revés, para considerarse balanceado la altura debe dar -1/0/1

En algunas ocasiones el árbol puede ser secuencial, lo que hace que el árbol pierda su propósito, por ello el árbol debe ser balanceado. Al insertar un nuevo nodo se debe balancear a esto se le conoce como "rotación". Después de la rotación se debe devolver en el path para re calcular el balance. Solo los nodos en el path de búsqueda están alterados.

La rotación de se hace donde se encuentra el des balance y se hace en sentido contrario al des balance, esta puede ser a la derecha o a la izquierda.


