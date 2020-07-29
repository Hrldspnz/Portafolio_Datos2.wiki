## Clase 15

### Aplicaciones de los algoritmos genéticos

Hay distintas bibliotecas e implementaciones de código que se pueden encontrar fácilmente en internet. Puede realizar distintas configuraciones para una red neuronal. La programación genética cuenta como una aplicación de los algoritmos genéticos.

Se busca que se ejecute en la menor cantidad de tiempo con la mayor exactitud y se presta mucho para la experimentación.

No es 100% aleatorio ya que apartir de datos anteriores se toman otros para realizar
mas pruebas

### Algoritmos greedy

Consta de construir una solución en pequeños pasos, busca lo mejor que puede obtener en el momento. Posee 2 funciones:

* Función objetiva que asigna un valor a la solución
* Función solución indica que obtuvimos una solución para el problema 

El algoritmo puede ser:
* Determinista, es decir, siempre con la misma entrada se produce la misma salida
* Probabilístico no siempre produce la misma salida pero puede quedarse ejecutando pero puede encontrar varias soluciones


## Clase 16

Diferencia entre almacenamiento primario y secundario. En la actualidad no existe mucha diferencia debido a los avances producidos en el almacenamiento 

### HDD

No volatil

Almacena datos en platos rígidos que rotan a gran velocidad con superficies magnéticas, están apilados uno sobre otro. Posee ajugas que se van moviendo para la lectura/escritura de información

Son referidos como almacenamiento de acceso directo por ende tiene menor latencia en la búsqueda de archivos

Se dividen en pistas, circulos concéntricos

Pista exterior es la 0, las pistas se divide en sectores estos agrupan clusters, tiene un sector para el inicio y final de cada uno

Cada plato tiene 2 lados

la cabeza debe: localizar el disco, luego la pista y el sector tomando en cuenta distintos tiempos 

Existen 2 tipos de tegnologias:

* IDE (obsoleto), ATA - SATA(upgrade del ATA)
* SCSI conjunto de estandares para conectar una computadora con otros dispositivos

disk arrays

Mirroring es la replicacion de la informacion de un disco en otro disco

#### bits de paridad

utiliza los bits de paridad para verificar errores en la informacion del disco

* paridad par: numero de 1 de un array debe ser impar

* paridad impar: numero de 1 de un array debe ser par

### RAIDS

* Raid 0: (revisar mejor)se produce cierto mirroring pero se hace a nivel de software a menos que se haga a nivel de hardware

* Raid 1: a nivel de hardware hace mirroring, deben ser al menos 2 discos 

* Raid 2: no es muy usado, se sincroniza el giro de los discos

* Raid 3: parecido al raid 2

* Raid 4: almacena los bits de paridad en un solo drive

* Raid 5: requiere al menos 5 discos, si uno falla puede seguir trabajando, lectura rapida, escritura lenta, usar XORT para reconstruir datos

* Raid 6: Similar al raid 5

* Raid 10: tiene mayor de redundancia, los discos primarios se espejan en los secundarios, minimo necesita 4 discos

### Sistemas de archivos 

Son representadas de manera abstracta como archivos. La informacion se almacena de manera persistente(no se borra cuando se apaga la pc)

Hay varios tipos:
 
Ext2, Ext3, NTFS, FAT, FAT32, CDFS(cd rom)

Algunos requerimientos que necesita son:

* Persistencia
* Velocidad, tamaño
* Compartir
* Protección
* Fácil uso 
* Acceso random

### Secuencia de Bytes 

Un archivo es una secuencia de registro 

### Tipos de archivos

* Regulares

* directorios

* De carácter especial(usados por el sistema)

* archivos de bloques 

* binarios

* Librerías

acceso random

Metadatos 

directorios

layout

files

La desfragmentación es extremadamente cara en memoria secundaria
listas enlazadas de ubicación de archivos para mantener cada archivo en una lista de bloques
de discos

index-node (i-node)
tiene 15 punteros
12,

