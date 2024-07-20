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