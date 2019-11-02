## Splay tree 
Es una implementacion mas eficiente de un árbol binario que reduce el tiempo de búsqueda.

Su implementacion consiste en que si un nodo es accedido probablemente sea accedido de manera frecuente, para ello cuando un nodo es buscado en el árbol este se reorganiza para mover el nodo a la raíz del árbol. Con esto los elementos mas usados están mas arriba en el árbol.

En este tipo de árbol no hay altura o balance.

Tiene 3 tipos de rotaciones:
- Zig/Zag o simple (izq o der) 
- Zig Zag / Zag Zig (izq, der / der, izq)
- Zig Zig / Zag Zag (izq, izq / der, der)

Cuando un item es insertado se hace un "splay" Cuando se hace una busqueda a se accede al nodo dependiendo de su busqueda, se puede encontrar el max o el min

