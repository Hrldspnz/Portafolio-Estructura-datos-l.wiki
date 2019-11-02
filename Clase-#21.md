### Busqueda hash/Funciones hash
Calcula la posición exacta del elemento buscado sin necesidad de buscar donde se encuentra.
Puede usarse en acceso a datos o para seguridad. Mapas largos de datos o pequeños datos 

Puede mapear diferentes llaves al mismo indice. Cada slot se llama bucket, transforma las llaves en indices 

La función básica hash es para números, es recomendado usar números primos, Dentro de los mas usados están "MD5" y "SHA"

#### Cual es su problema?
Puede tener colisiones de 2 datos diferentes con la misma clave. Puede ser por el uso de un hash incorrecto.


