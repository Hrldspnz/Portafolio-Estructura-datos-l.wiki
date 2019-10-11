## Insertion Sort
Se quiere ordenar personas por su altura pero algunos ya se encuentran ordenados entonces: 
- Se compara al primero con el segundo, si es menor realiza el cambio
- Se mueve una posición y si es menor lo intercambia y retrocede una posición para compararlo con el anterior
- Si es menor realiza el intercambio, de no ser así regresa a la posición donde quedo en la primer comparación, es decir si estaba comparando al de la quinta posición realiza el proceso anterior y luego regresa a la quita posición nuevamente y continua con la siguiente

## Shell Sort
Esta basado en el insertion Sort pero lo hace mas eficiente 

Es bueno para arrays de tamaño medio 

Ordena de la siguiente manera:
- Divide el array en 2 partes y compara el primero de la primera mitad con el primero de la segunda mitad y asi sucesivamente 
- Luego divide la mitad en 2 y compara como el insertion sort, por ejemplo se tiene un array de 8 entonces se divide en 2 partes de 4 y luego esas se dividen en 2 partes de 2
