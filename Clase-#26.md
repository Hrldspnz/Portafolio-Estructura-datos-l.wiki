## Heap tree 
Es un tipo de árbol especial ya que combina un árbol binario con una cola de prioridad. Este se rellena de izquierda a derecha

Su formula para calcular la posición(k) es:
- Padre ---> hijo izq : (k * 2) + 1 / Padre ---> hijo der : (k * 2) + 2
- Hijo  ---> padre (k - 1) // 2

La raiz tiene el valor con mayor prioridad.

En caso de remover se remueve el valor con mas prioridad(la raíz), esto deja el árbol incompleto, para completarlo se pone como raíz el ultimo elemento insertado y luego se hacen rotaciones hasta que el de mayor prioridad en la raíz

## Arboles N-arios
En estos arboles los nodos pueden tener n cantidad de hijos, para esto en los nodos sus hijos se almacenan en listas

## B trees
Buscan administrar la memoria de mejor manera, gestiona grandes cantidades de datos