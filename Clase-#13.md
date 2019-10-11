## Algoritmos de ordenado
Como calcular la eficiencia del algoritmo?

Se mide por el num de comparaciones que haga, entre mas comparaciones haga menos eficiente se vuelve el algoritmo

## Selection Sort
Se tiene una lista de nombres y se desea ordenarla en orden alfabetico.

Como resolverlo?

- Encuentre el nombre que va primero 
- Escribalo en una nueva hoja 
- Elimine el nombre de la lista original
- Continué este ciclo hasta que todos los nombres estén ordenados 
- Tome en cuenta que mantener una segunda lista ocupa mas memoria, para evitar esto se pueden hacer intercambios dentro de la misma lista seleccionando el elemento mas bajo

## Bubble Sort
Un algoritmo muy conocido pero poco eficiente. Tenemos por ejemplo una fila de personas que se desea ordenar por tamaño, para ordenarla se deben seguir los siguientes pasos:

- Se inicia con el de la izquierda y se compara con la posición siguiente, es decir la pos 0 con la 1
- Si el de la izquierda es mas alto, se intercambian, si no se queda en la misma posición
- Muévase una pos a la derecha para comparar la pos 1 con 2
- Continué hasta llegar al final 
- Para este punto el mas grande es el final, pero se deben hacer n(n-1) comparaciones por lo que se hace muy ineficiente
