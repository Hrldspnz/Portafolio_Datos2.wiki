## Clase 3

El profesor explica como funciona un C/C++ al ejecutar un programa

Continuando con el tema de memoria, si no se libera memoria queda el espacio ocupado a esto se le llama "Memory leak". El SO se encarga de compactar la memoria, compacta los espacios en blanco. Este es un proceso lento ya que se reasignan los programas.

### Que usar Heap o stack?
Debe escoger la herramienta adecuada para lo que necesita. 

Use el heap si necesita asignar varios bloques de memoria, almacenar una variable durante bastante tiempo, crear una estructura que crezca dinamicamente, en general cuando necesite mayor control.

Use el stack si se usan variables bien conocidas, las variables no crecen dinamicamente, si una variable solo esta en el scope en el que están usados.

Con el tiempo la decision sera mas fácil.


### Que es un puntero?
Es una variable que almacena una posición de memoria de una variable
Existen muchas cosas que se pueden hacer punteros, es una de las cualidades mas poderosas de C, pero es de las mas temidas ya que con los punteros se puede controlar y manipular la memoria.

Cuando una variable es declarada se le asigna memoria. Con el nombre de la variable se puede leer o escribir en su valor. El puntero no guarda el valor directamente solo apunta a el, almacena una referencia a otro valor, la dirección en memoria del valor.

Es un tipo especial de datos, se declara de la siguiente manera

```cpp
int * puntero
double * puntero
char * puntero
```

Cuando un puntero es declarado se asigna memoria dependiendo del tipo de dato. Son definidos para lidiar con variables en el heap. 

Para asignar un valor apuntado use el operador &.

Para obtener el valor apuntado use el operador *.


## Clase 4

Esta clase se sustituye por una conferencia acerca del machine learning 
 