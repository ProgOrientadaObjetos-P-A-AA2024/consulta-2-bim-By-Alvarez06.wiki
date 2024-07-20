La programación orientada a objetos permite la creación de clases que pueden heredar propiedades, métodos y comportamientos de otras clases existentes. En Python, la herencia es una característica fundamental que facilita la creación de clases derivadas a partir de una clase base.

Para implementar la herencia en Python, se utiliza una sintaxis simple que implica la creación de una nueva clase que hereda atributos y métodos de una clase base. Para definir una clase derivada en Python, basta con añadir el nombre de la clase base entre paréntesis después del nombre de la clase derivada.

El polimorfismo, por su parte, es una característica que permite el uso intercambiable de objetos de diferentes clases. Esto implica que un mismo método o función puede aplicarse a diferentes tipos de objetos, sin necesidad de conocer los detalles específicos de cada uno. En Python, el polimorfismo está estrechamente vinculado a la herencia y a la sobreescritura de métodos.

La sobreescritura de métodos es una técnica que permite alterar el comportamiento de los métodos heredados de la clase base en la clase derivada. Esto se logra definiendo un método con el mismo nombre en la clase derivada que en la clase base. Cuando se invoca el método en la clase derivada, el intérprete de Python buscará primero la definición en la clase derivada y, si no la encuentra, la buscará en la clase base.

En Python, también es posible acceder a los métodos heredados de la clase base utilizando la función super(). Esto permite llamar directamente al método de la clase base desde la clase derivada, lo que ahorra tiempo y esfuerzo en la reescritura de código.

# Ejemplo Básico de Herencia
A continuación en este primer ejemplo, se ilustra el concepto de herencia básica en Python mediante la creación de una clase base denominada **Animal** y dos clases derivadas denominadas **Perro y Gato**. La herencia permite que las clases derivadas hereden atributos y métodos de la clase base, proporcionando una estructura que facilita la reutilización de código y la organización jerárquica.

Clase Base: Animal
La clase Animal se define con un constructor **(__init__)** que inicializa el atributo nombre. Además, contiene un método abstracto hacer_sonido, el cual no está implementado en la clase base y se espera que las clases derivadas lo implementen.

![image](https://github.com/user-attachments/assets/668eba47-f038-4775-8d42-f182d6e987b2)

Una vez creada la clase base o también llamada **clase padre**, se crean las clases Perro y Gato, las cuales heredan de la clase Animal. Ambas clases implementan el método "hacer_sonido", proporcionando su propia versión del método. Se puede apreciar que para dar a entender que estas clases se extienden o heredan de Animal, se crea la clase seguido de el nombre de la clase padre en paréntesis.

![image](https://github.com/user-attachments/assets/2a932014-043c-45de-a7ce-036f412ffb1b)

Para el uso de estas clases, se crean instancias de las clases extendidas "Perro" y "Gato" y se utiliza tantos los constructores como los métodos heredados:

![image](https://github.com/user-attachments/assets/490c1785-b10c-4620-9490-d5c66e013c30)

Gracias al ejemplo básico visto, podemos apreciar con mayor facilidad algunas de las características que comparte el lenguaje de programación Python con el lenguaje al que estamos más familiarizados como lo es JAVA:
* Podemos ver como nos permite colocar constructores para darle valores a los atributos de la clase 
* Así como crear funciones que será implementadas por las clases que se extiendan de la clase padre.
* Además podemos apreciar como al llamar a estos en el **main**, se hace de una manera muy parecida, escribiendo el nombre del objeto creado junto con un punto (.) y seguido de la función a llamar

## Implementación de "super()" para el acceso a la Clase Padre
En este segundo ejemplo a continuación, se demuestra el uso de la función **"super()"** para acceder a métodos de la clase base en Python, destacando la importancia de la reutilización de código y la organización jerárquica en la programación orientada a objetos.
Primero se procede con la creación de la **Clase Padre**, en este caso "Persona". La clase Persona se define con un constructor "(__init__)" que inicializa los atributos nombre y edad. Además, contiene un método "mostrar_info" que imprime la información de la persona, es decir, sus dos atributos antes mencionados.

![image](https://github.com/user-attachments/assets/0f14ede7-55ba-4af5-8be3-b31eaa5b07e7)

Seguido, creamos una clase la cual va a heredar de Persona. La clase **Estudiante** hereda de "Persona" y extiende su funcionalidad añadiendo el atributo "carnet". En el constructor de Estudiante, se utiliza la función super() para invocar el constructor de la clase base y así inicializar los atributos nombre y edad, agregando también como parámetro en el constructor el atributo propio de la clase. Además, Estudiante redefine el método "**mostrar_info**" para incluir la matrícula del estudiante, pero también llama al método mostrar_info de la clase base usando super() para evitar la duplicación de código.

![image](https://github.com/user-attachments/assets/2801d983-ddbe-432c-97ef-3bf213716087)

Podemos apreciar así como, al igual que Java, Python nos permite el uso de las funciones de la clase Padre, así como sobrescribir en ellos utilizando la función "super()"

# Ejemplo de Polimorfismo en Python
El polimorfismo es una técnica en la programación orientada a objetos que permite que diferentes objetos respondan de manera única a la misma llamada de método. En Python, esto se facilita mediante el uso de clases y funciones, lo que aumenta considerablemente la flexibilidad de nuestras implementaciones.

Para ilustrar este concepto, consideremos un ejemplo. Imaginemos una clase **"Figura"** que contiene un _**método abstracto "area()".**_ La intención de esta clase es que cualquier figura que deseemos modelar, ya sea un cuadrado, un círculo, un triángulo, etc., siempre tendrá una propiedad de área. Así, podemos crear una clase "Cuadrado" que herede de "Figura" y proporcione su propia implementación del método "area()", calculando el área del cuadrado. De manera similar, podemos hacerlo para otras figuras como un "Círculo" o un "Triángulo".

![image](https://github.com/user-attachments/assets/356595d8-c1ff-468b-80de-86f2bfbbc786)

Al haber definido nuestras clases, se puede crear un método que acepte cualquier objeto de tipo "Figura" y usar el método **area()** para calcular el área de la figura a desear.

![image](https://github.com/user-attachments/assets/13c592d8-025d-4b23-92d7-e678fa2aee22)

# Similitudes principales entre Java y Python en Herencia y Polimorfismo
Una vez analizado el uso y codificación de los conceptos de herencia y polimorfismo en Python, podemos destacar ciertas similitudes:
1. Concepto Central
* Java: El polimorfismo permite que una misma interfaz o método pueda ser implementado de diferentes maneras en distintas clases. Esto se logra a través de la herencia y la implementación de interfaces.
* Python: El polimorfismo también permite que un mismo método pueda tener diferentes comportamientos en distintas clases, aprovechando la herencia y los métodos de clase.
2. Herencia
* Java: Las clases pueden heredar de una clase base y sobrescribir sus métodos para proporcionar implementaciones específicas.
* Python: Las clases también pueden heredar de una clase base y redefinir sus métodos para comportarse de manera específica según la subclase.
3. Sobreescritura de Métodos
* Java: Las subclases pueden sobrescribir los métodos de la clase base para ofrecer una implementación específica.
* Python: Las subclases pueden redefinir los métodos de la clase base para proporcionar su propia implementación.
4. Interfaces y Métodos Abstractos
* Java: Las interfaces y las clases abstractas permiten definir métodos que deben ser implementados por las clases derivadas.
* Python: El módulo **ABC** (abstract method) permite definir métodos abstractos que deben ser implementados por las clases derivadas.

Podemos concluir entonces que, aunque Java y Python tienen diferencias en la sintaxis y algunas características del lenguaje, ambos soportan el polimorfismo de manera similar a través de la herencia, la sobreescritura de métodos y el uso de interfaces o métodos abstractos. Esto permite diseñar sistemas flexibles y extensibles en ambos lenguajes.