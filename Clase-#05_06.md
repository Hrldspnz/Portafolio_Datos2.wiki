## Clase 4 asíncrona 
Para esta clase se asignan videos referentes a c++

Videos 

[Video 1](https://www.youtube.com/watch?v=77s9vqrTOwg)
1- Void o puntero genérico:

Un puntero es una variable que almacena la direccion de otra variable, debe ser del mismo tipo de la variable a la que apunta

se crea como 
```cpp
(variable) int var 
(puntero)  int *ptr
(asignacion) *ptr = &var;
```
Se puede castear el tipo de variable (int *)

[Video 2](https://www.youtube.com/watch?v=a-jiPHY_gi4)
2- Constructors:

Un constructor es una función miembro cuya tarea es inicializar objetos de su clase se llama de manera automática

[Video 3](https://www.youtube.com/watch?v=zzLc7HVIRsQ)
3- Constructors 2:

Syntaxis del constructor

```cpp
	class_name()
	{
	//cuerpo
	}
```
El constructor es especial porque su nombre es el mismo que tiene la clase y es llamado cuando un objeto de la clase es creado, se declara en la sección public, no tiene ningún return

[Video 4](https://www.youtube.com/watch?v=uEz8ZLkw44o)
4- Constructor copy:

Es usado para declarar e inicializar un objeto desde otro objecto, por ejemplo

```cpp
{
ejamplo obj1(50);
ejemplo obt2(obj1);
return 0
}
```
Esto lo que hace es usar los datos del objeto 1 para crear el objeto 2
No se necesita código extra para esto, el compilador automáticamente copia el constructor

[Video 5](https://www.youtube.com/watch?v=_2fTcwdemSo)
5- Overloading:

Significa asignar multiples funciones o trabajos 

[Video 6](https://www.youtube.com/watch?v=jcn70G4YhPw)
6- Unary operator overloading:

Syntaxis

```cpp
return type classname::operador operador siendo sobrescrito (lista de parámetros)
{
//body
}
```

Podemos utilizarlo por ejemplo para sobrescribir el "+" para que sume objetos. Pero hay dos tipos de operadores los unarios(++,--) y los binarios(+,-,* que requieren dos operandos)
no podemos sobrescribir cada operador hay excepciones

[Video 7](https://www.youtube.com/watch?v=7QVvV-dkyvE)
7- Binary operator overloading:

Sobrescribiendo el operador binario "*"

```cpp

multipl multipl::operador * (multipl c)
{
	mult temp;
	temp.first = first*c.first;
	temp.second = second*c.second;
	return temp
}
```

[Video 8](https://www.youtube.com/watch?v=C_nLA3hfw8E)
8- Shallow and deep copy:

Shallow copy es cuando el compilador automáticamente copia el constructor
Deep copy es cuando manualmente escribimos código para copiar objetos
A veces podemos necesitar hacer deep copy para tratar por ejemplo con punteros ya que a la hora de copiar un objeto el puntero sera el mismo

[Video 9](https://www.youtube.com/watch?v=ErMKBh1pobg)
9- Paso por valor y por referencia:

Pass by value es cuando al llamar un método enviamos un valor, en el método se crea una nueva variable que actúa como una copia de la variable enviada, y al final retornamos la variable
Pass by reference hay una pequeña diferencia, utilizamos "&" como un referencia del dato así que las dos variables están conectadas así no se necesita retornar ninguna variable 

[Video 10](https://www.youtube.com/watch?v=IxFChpxFztg)
10- Arrays:

Un array es una variable que puede almacenar multiples datos
Syntaxis Data_type variable_name[number of elements];
```cpp
int arr[5];
poner valores
int arr[5] = {1,2,3,4,5}
```

[Video 11](https://www.youtube.com/watch?v=adwZupCx0Gg)
11- Comentarios:

Los comentarios son una función util a la hora de trabajar en equipo ya que es mas fácil para los demás participantes entender el código hecho por otro 
El compilador ignora los comentarios así que no afecta el código
se puede comentar una sola linea con doble slash[//] o varias determinándolos con [/* y */]

[Video 12](https://www.youtube.com/watch?v=WHj_PlkB9gk)
12- Clases y objetos 1:

Una clase se podría definir como una clase de molde con ciertas características, mientras que un objeto es una instancia de la clase con las características de la clase pero cada objeto puede ser diferente de otro 
Por ejemplo 
los automóviles son una clase, pero cada automóvil es diferente de otro sin embargo todos son automóviles 

[Video 13 ](https://www.youtube.com/watch?v=4drAhgFroKc)
13- Clases y objetos 2:

Puede tener distintas capas de visibilidad (private, protected, public)
private: si las variables son privadas solo los métodos de la clase pueden acceder a ellas, los métodos también pueden fijarse solo para una clase (void nombre_de_clase::) así lo indicamos
Protected: solo las clases en la misma pagina pueden tener acceso
public: cualquiera puede tener acceso

[Video 14 ](https://www.youtube.com/watch?v=L0TfYL9l868)
14- Clases y objetos 3:

A la hora de definir la visibilidad se debe tomar en cuenta que: los objetos no pueden acceder a metodos privados, los objetos no pueden tener el mismo nombre

[Video 15](https://www.youtube.com/watch?v=Q6AGkTA-mrA)
15- Clases y objetos 4: 

En este video se establecen algunos errores y el paso de variables

[Video 16](https://www.youtube.com/watch?v=3hn4yleAokw)
16- Clases y objetos 5: 

Programa para comprensión

```cpp
#include<iostream>
using namespace std;

class Complex
{
	int first, second;
public:
	void getdata(int x, int y)
	{
		first = x;
		second = y;
	}
	void showdata();
	Complex add(Complex c)
	{
		Complex temp;
		temp.first = first + c.first;
		temp.second = second + c.second;
		return temp;
	}

};

void Complex::showdata()
{
	cout<<"first ="<<first<<"/nSecond ="<<second<<endl; 
}

int main()
{
	Complex c1,c2,c3;
	c1.getdata(5,10);
	c2.getdata(25,15);
	c3=c1.add(c2);
	c3.showdata();
	return 0;
}
```



## Clase 6

El shallow copy hace una copia de las referencias no de los datos.

El deepcopy hace una copia de los datos y referencia.

Cuando se declara un array y se asigna un puntero lo que hace es asignar un bloque de memoria al array y el puntero apunta hacia el primer elemento

* se utiliza para ver la pos de memoria
* se utiliza para ver un valor o declarar un puntero

Paso por referencia: se cambia el dato en la pos original 

Paro por valor: se crea una copia del valor obtenido