## B trees 
Buscan administrar mejor la memoria. Gestiona grandes cantidades de datos. Las estructuras de datos deben ser optimizadas para reducir las operaciones en el disco o hacerlas más rápido 

### Propiedades de B tree
- Si la raíz no es una hoja, tienen un máximo de "m" ramas pero no menos de 2 hijos 
- Todas los nodos que no son hojas(menos la raíz), tiene entre m/2 y m hijos
- Un nodo que no sea hoja con n-1 "keys" debe tener n hijos
- Todos los nodos menos la raíz tiene el menos (m/2)-1 "Keys" y un máximo de m-1 "keys"
- Todos los "keys values" en un nodo debe estar en orden ascendente 
- Todas las hojas deben estar al mismo nivel 

Un B tree siempre está perfectamente balanceado. Sus nodos se llaman páginas. Tiene como propósito  reducir la profundidad de un árbol y la memoria en disco.

### Para la inserción
- Buscar la llave a insertar en el árbol, hace una búsqueda en el path determinado por las llaves en las paginas
- Si el nodo no está en el árbol terminara en una hoja 
- Si la hoja no está llena, hace un split en el nodo 

#### Split a un nodo 
- Se separa el nodo a la mitad, en el mismo nivel 
- La llave que está en el medio sube hacia arriba en el path de búsqueda para insertarlo 
- La ascensión de la llave que está en el medio puede propagarse hasta la raíz

#### Borrado de un nodo 
- Es análogo a la inserción pero un poco mas complejo
- Hay que asegurarse de que el nodo no sea muy pequeño, solo la raíz puede tener menos de m/2 keys
- Hay tres casos

- 1. La llave "k" esta en un nodo "x", es una hoja y tiene más de (m/2)-1 keys: Para este caso simplemente se elimina
- 2. a)La llave "k" esta en el nodo "x", no es una hoja: para este se elimina "k" y se reemplaza por el más alto de la izquierda de "k"
- 2. b)El nodo inferior no es mayor a (m/2)-1 entonces se juntan los nodos y se elimina "k" (Los nodos solo se juntan si se cumple la condición)
- 3. a)Borar un "k" y puede reorganizar el árbol o solo borrarlo
- 3. b)Se baja el menor del nodo y se sube el menor del hijo derecho

## Expresión trees 
Son arboles binarios para representan operaciones se puede recorrer de 3 formas:
- Pre-orden
- In-Orden
- Post-orden