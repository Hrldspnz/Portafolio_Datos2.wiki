## Clase 5

### Que es un algoritmo 

Es un conjunto finito de pasoso para resolver un problema, realiza operaciones computacionales. Cada paso esta definido de forma precisa, tiene una entrada y salida bien definida. El resultado de cada paso se define de forma única, para cada entrada, es decir, misma entrada misma salida.

El análisis de algoritmos estima el consumo y eficiencia de un algoritmo, se pueden clasificar por rendimiento o por tareas, predecir y parámetros

El rendimiento es afectado por:

CPU, memoria, hdd , compilador, lenguaje , SO, developer, tamaño de entrada, aplicaciones corriendo de fondo

Que se puede usar para medir un buen algoritmo?

Tiempo de cpu, espacio de memoria, etc

Como se comparar algoritmos?

Usando la misma pc, Medidas empirica(benchmark0), Simulación datos simulados, analítico modelo matemático

Cual es el mejor enfoque?
normalmente se opta por complejidad computacional:

* Mejor caso
* Caso promedio
* Peor caso

### Notación BigO
Expresa el tiempo de computación
Puede ser: constante, log, lineal, log lineal, cuadrático, exponencial 

## Clase 6

### Algoritmos de búsqueda

#### Búsqueda secuencial 

Es el algoritmo mas simple que hay, es usado para buscar un elemento en un vector o lista. Tiene complejidad lineal. En el peor caso llega hasta el final de la lista.

#### Búsqueda binaria 

Encuentra un numero en un array ordenado, compara el elemento con el centro del array y si el elemento coincide entonces devuelve el índice sino ejecuta otra vez el algoritmo con el lado izquierdo o derecho. Tiene complejidad logarítmica o(log).

#### Búsqueda interpolar
Es una modificación de la búsqueda binaria. Tiene complejidad lineal

### Hashing

Se implementa una función que con determinado valor x produce y, donde x seria el índice almacenado. Se pueden mapear grandes conjuntos de datos a unos mas pequeños, es un método de búsqueda rápido. Sin embargo puede que varias claves tengan el mismo índice. Cada slot en el hash tiene un conjunto de datos, los slots son denominados "buckets" que se transforman las llaves a índices. La función ideal para el hash es biyectiva o inyectiva

#### Métodos:
* Aritmética modular
* Mid-square: elevar al 2, luego se usan "R" dígitos del medio
* Truncado: ignore una parte de la llave y use el resto como índice del array, no es necesario que sean sucesivos
* folding: divide la llave en partes y luego las combina 

### Cual es el problema del hash?

Se pueden dar colisiones, 2 o mas valores pueden tener el mismo índice, escoger una función hash equivocada.

#### Colisiones 

La mayoría de slots pueden quedar vacíos y unos pocos llenos y con muchas colisiones, las tablas de hash pequeñas con muchas llaves deberían estar ordenadas, el tratamiento de colisiones en algunos casos puede ser muy costoso.

#### Como lidiar con las colisiones?

Teniendo el mejor algoritmo posible para calcular las llaves

### Pathfinding

Encuentra la ruta mas corta entre dos puntos puede usarse para resolver laberintos, esta basado en el algoritmo de Dijkstra podemos abstraer su funcionalidad diciendo que explora sus nodos adyacentes y seleccionar el camino mas corto, usualmente es implementado para ser ejecutado sobre una matriz
cada celda de la matriz es un nodo. Este tipo de algoritmos es usado en juegos de estrategia, no existen obstáculos simplemente se compara el eje x y el eje y

#### Object tracing

Es una estrategia para resolver laberintos
"si usted sigue una pared del laberinto por la derecha o por la izquierda eventualmente llegara al la salida"

#### Búsqueda en amplitud

Esta basado en búsqueda de grafos, el problema tiene una celda inicial y una final entonces visita cada celda a un salto de distancia si no encuentra la meta, visita las celdas a 2 saltos de distancia, sino a 3 saltos y así hasta que encuentre la meta, es un algoritmo que va a encontrar la meta pero es ineficiente.

#### Búsqueda en distancia

Esta basado en la distancia mas corta al objetivo, el algoritmo toma la mejor decisión y va a procesar menos celdas pero podría no ser el mas apropiado para encontrar el camino mas corto.


 


