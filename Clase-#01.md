## Clase 1

### Administración de memoria 
Un So es una capa de software que opera sobre el hardware, este es el encargado de administrar los recursos de la computadora. Determina cada paso, cunado se ejecuta y por cuanto tiempo. También proporciona un API.

### Funciones principales
1. Administra procesos
2. Administra memoria
3. Administra archivos y disco duro

### ¿Qué es administración de memoria? 
Son diferentes esquemas que han ido evolucionando, desde el concepto de un solo bloque de memoria, hasta la memoria virtual.

### La RAM
La RAM es un recurso muy valioso, en la actualidad es mas accesible y barato que antes.
La parte del SO que administra la memoria se llama "memory manager".
La memoria no tiene separación física 

Con el tiempo aparecieron mas esquemas. También podemos encontrar diferentes elementos como:
* Espacios de dirección: cada programa tiene una sección de la memoria asignada 
* Registros de base y limite
* Recolocacion dinámica 
* Multiprogramacion de intercambio 



## Clase 2

### Administración de memoria
El CPU hace uso de registros internos, en caso de no encontrar lo que busca se dirige a la memoria cache, si no va al disco duro 

#### Swapping
Cuando se le asigna la memoria se deja un espacio para que el programa pueda crecer.Si el programa es variable no tiene un espacio fijo sino que se le asigna un rango para que pueda crecer. Lo que se almacena en memoria después de cierto tiempo de inactividad se cambia de memoria a disco duro. 

#### Memoria virtual
Cada programa tiene su memoria para ello utiliza "paginacion" que son paginas del mismo tamaño asignadas por el SO. Cada pagina tiene un pequeño rango. Si a la hora de buscar un dato, este no se encuentra entonces se dice que hay un fallo de pagina y luego procede a buscarlo en el disco duro

### Administración de memoria a nivel de programación
Un programa en ejecución tiene bien conocida su estructura para memoria donde aparece el concepto de "stack". Este es una sección de memoria la cual se comporta como LIFO. Cada frame es una llamada a una función. Cuando una función es llamada se agrega un nuevo stack y cuando la función termina el stack se remueve.

### Cada "stack frame" tiene:
* Espacio de almacenamiento para variables automáticas para las nuevas funciones llamadas
* Linea de numero de las funciones llamadas

Cuando un stack se elimina se libera todo su espacio. Hay un limite de tamaño variable, este limite puede ayudar a entender como funciona el stack

### Heap
El heap es una sección de memoria layout. Este a diferencia del stack no es administrado de manera automatica. El programador interactua de manera directa con el heap, este puede Alojarla, desalojarla o re dimensionar la memoria por medio de los comandos: malloc, calloc, realloc, free

### Se puede evitar usar el Heap?
Si pero se pierde parte del control y se restringe lo que se puede hacer. Se pierden interesantes estructuras de datos.
