## Clase 17

En esta clase se realiza una prueba del algoritmo de huffman

## Clase 18

#### Reducción en taza de bits

Reduce la cantidad de bits utilizada 

### Tipos de compresión

* lossless compresion reduce la cantidad de bits eliminando redundancias (no se pierde información)

* lossy compression reduce bits identificando información innecesaria y la remueve(Se pierde algo de información) la secuencia original no puede ser generada de la secuencia comprimida, los algoritmos pueden usar aproximaciones inexactas, sin embargo es la mas utilizada para multimedia 

* Arithmetic compresion usado el lossless y lossy asignando valores de bits mas pequeños a los caracteres mas usados y los
valores de bits mas altos a los caracteres menos usados

### Algoritmo de huffman

En una primer pasada se obtienen las estadísticas de los datos. Los símbolos son ordenados dependiendo de la probabilidad. Se crea un árbol con los datos 

La secuencia de compresión puede producir la secuencia original

Inicia la descompresión desde la raíz

Baja en el árbol con forme entran los bits un 0 es a la derecha y un 1 es a la izquierda hasta llegar a una hoja lo que indica la lectura del símbolo y sigue con el siguiente símbolo
