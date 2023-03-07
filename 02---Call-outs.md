En esta sección se describe cómo utilizar uFFI en Pharo para realizar _call-outs_, es decir, llamadas a funciones externas.

# Ejemplo sencillo

Supongamos que queremos invocar la función `clock` que forma parte de la librería estándar de C (`libc`).

La declaración de esta función podemos consultarla con un simple `man clock` y es la siguiente:

``` C
 clock_t clock(void);
```

De momento, para simplificar, vamos a considerar que el valor retornado es un número entero sin signo (`uint`), en lugar de `clock_t`, con lo que la declaración de la función sería la siguiente:

``` C
 uint clock(void);
```

## Bindings

Para poder llamar a la función `clock` desde Pharo, necesitamos definir un _vínculo_ (**binding**) entre un método de Pharo y esta función.

Los `bindings` uFFI son clases y métodos que proporcionan una manera orientada a objetos de acceder a bibliotecas C, implementando el _pegamento_ necesario para enlazar el mundo Pharo y el mundo C.

Para declarar este binding, creamos la clase `FFITutorial` en Pharo:

``` Smalltalk
Object subclass: #FFITutorial
	instanceVariableNames: ''
	classVariableNames: ''
	package: 'FFITutorial'
```
y un método de clase que utiliza el mensaje `ffiCall:library:` del marco uFFI para indicar la declaración de la función foránea (primer argumento) y dónde puede encontrarse (segundo argumento):

```Smalltalk
FFITutorial class >> ticksSinceStart

	^ self ffiCall: #( uint clock #(  ) ) library: 'libc.dylib'
```

En Linux la librería sería `libc.so.6` y en Windows `msvcrt.dll`.

La declaración de la función invocada (primer argumento) consiste en un Array literal de strings en Pharo que contiene el tipo del valor retornado, el nombre de la función y sus argumentos en forma de otro Array (en nuestro ejemplo un Array vacío, ya que la función clock no recibe argumentos).

Ya podemos utilizar el nuevo binding, para lo que podemos imprimir o inspeccionar el resultado de la siguiente expresión en un Playground de Pharo:

```Smalltalk
FFITutorial ticksSinceStart
```

El resultado debería ser el número de _ticks_ de reloj transcurridos desde que el proceso de Pharo se inició.

Cuando se invoca este _binding_ en Pharo, uFFI se ocupa de realizar las siguientes tareas necesarias para invocar la función foránea y devolver el resultado. En general:

* uFFI busca la biblioteca especificada en el sistema anfitrión.
* Una vez la encuentra, carga la biblioteca C en la memoria.
* Indexa la función especificada dentro de la biblioteca.
* Transforma los argumentos Pharo (si los hubiera) y los coloca en la pila.
* Realiza la llamada a la función C.
* Por último, transforma el valor devuelto en un objeto Pharo.

# Marshalling de valores

La función foránea devuelve un tipo C `uint` (un conjunto de bytes que se extraen de la pila) que debe transformarse en un objeto de Pharo `SmallInteger`.

Este proceso de transformación de valores entre diferentes representaciones internas se denomina **marshalling** y en muchos casos es gestionado automáticamente por uFFI en Pharo.

Por ejemplo, uFFI realiza el marshalling automáticamente de los siguientes tipos estándar de C:

* Los tipos `uint`, `int`, `ulong`, `long` son convertidos en Pharo integers (small o long integers dependiendo de la arquitectura).
* Los tipos `float` y `double` de C son convertidos en Pharo floats.

El problema del marshalling es que para interpretar correctamente el significado de una secuencia de bits es necesario tener en cuenta aspectos como la ordenación de bytes, el tamaño del tipo, el alineamiento, etc. y manejarlos correctamente. **Un objeto puede decirte lo que es, pero una secuencia de bits sólo es una secuencia de bits.**

Por ejemplo, el valor C integer 0x0000000 (cuatro 0x00 seguidos) puede interpretarse como el small integer 0, el objeto `false` o un puntero `null` —dependiendo de la regla de marshalling seleccionada para realizar la inferencia del tipo.

![8 bytes, many meanings](https://raw.githubusercontent.com/blueplanelabs/Pharo-uFFI-Tutorial/main/images/8-bytes-many-meanings.jpg)

# Bibliotecas multiplataforma

Las bibliotecas suelen cambiar de nombre y localización en cada plataforma, con lo que se nos plantea el problema de cómo conseguir que nuestros bindings sean independientes de la plataforma.

Una primera solución podría ser declarar un conjunto de bindings, uno por cada plataforma, y decidir en runtime qué binding invocar comprobando la plataforma:

```Smalltalk
FFITutorial class >> ticksSinceStart [
    self platform isUnix ifTrue: [ ^ self ticksSinceStartUnix ].
    self platform isOSX ifTrue: [ ^ self ticksSinceStartOSX ].
    self platform isWindows ifTrue: [ ^ self ticksSinceStartWindows ].
    self error: 'Non-supported platform'
]

FFITutorial class >> ticksSinceStartUnix [
    ^ self ffiCall: #( uint clock() ) library: 'libc.so.6'
]

FFITutorial class >> ticksSinceStartOSX [
    ^ self ffiCall: #( uint clock() ) library: 'libc.dylib'
]

FFITutorial class >> ticksSinceStartWindows [
    ^ self ffiCall: #( uint clock() ) library: 'msvcrt.dll'
]
```

Sin embargo, esta solución tiene el problema de la repetición de código, con el consiguiente trabajo de mantenimiento cada vez que tengamos que modificar el diseño de nuestros bindings.

Para resolver este problema uFFI plantea la opción de utilizar objetos _FFILibrary_ en lugar de simples strings como hemos hecho anteriormente. La diferencia es que este objeto puede abstraer las diferencias entre plataformas, de manera que los cambios quedan circunscritos a dicho objeto. Además, al ser un objeto y no un simple string, puede incorporar comportamiento más complejo, como por ejemplo la búsqueda dinámica de las bibliotecas en función de la plataforma.

```Smalltalk
FFILibrary subclass: #MyLibC
    instanceVariableNames: ''
    classVariableNames: ''
    package: 'FFITutorial'

MyLibC >> unixModuleName [
    ^ 'libc.so.6'
]

MyLibC >> macModuleName [
    ^ 'libc.dylib'
]

MyLibC >> win32ModuleName [
    "While this is not a proper 'libc', MSVCRT has the functions we
need here."
    ^ 'msvcrt.dll'
]
```

Modificamos nuestro método de binding para utilizar el objeto biblioteca en lugar de un string:

```Smalltalk
ticksSinceStartWithMyLibC

	^ self ffiCall: #( uint clock #(  ) ) library: MyLibC
```

De esta forma, este código funcionará en las 3 plataformas sin necesidad de repetir la misma declaración de binding.

# Búsqueda de bibliotecas

Los métodos `unixModuleName`, `win32ModuleName` y `macModuleName` nos permiten buscar las bibliotecas con diferentes estrategias según la plataforma.

Por defecto, si estos métodos retornan paths relativos entonces la búsqueda se realizará a partir del directorio por defecto de bibliotecas en el sistema o adyacente al directorio de la VM utilizada. Si el valor retornado es un path absoluto, entonces se ignoran los directorios por defecto de la plataforma y la búsqueda se realizan únicamente en ese path específico.

Por ejemplo, para limitar la búsqueda de `libc.so.6` en el directorio `/usr/bin` podemos definir el método `unixModuleName` de esta manera:

```Smalltalk
MyLibC >> unixModuleName [
    ^ '/usr/bin/libc.so.6'
]
```

Ejemplos más complejos permiten buscar las bibliotecas en diferentes localizaciones potenciales (por ejemplo, en las utilizadas por distintas distribuciones de Linux):

```Smalltalk
CairoLibrary >> unixModuleName [

    "On different flavors of Linux, the path to the library may
differ, depending on the distro and whether the system is 32- or
64-bit."

    #(
        '/usr/lib/i386-linux-gnu/libcairo.so.2'
        '/usr/lib32/libcairo.so.2'
        '/usr/lib/libcairo.so.2' )
    do: [ :path |
        path asFileReference exists ifTrue: [ ^ path ] ].
    self error: 'Cannot locate Cairo library. Please check that it is installed on your system.'

]
```

# Compartiendo bibliotecas entre bindings

Es posible definir varios bindings para funciones de una misma biblioteca.

Por ejemplo, la función `time` también se encuentra en la biblioteca `libc`:

```Smalltalk
FFITutorial class >> time [
    ^ self ffiCall: #( uint time( NULL ) ) library: MyLibC
]
```

Ahora nuestros dos bindings están acoplados con `MyLibC`. Podríamos intentar este refactoring:

```Smalltalk
FFITutorial class >> myLibrary [
    ^ MyLibC
]

FFITutorial class >> ticksSinceStart [
    ^ self ffiCall: #( uint clock() ) library: self myLibrary
]

FFITutorial class >> time [
    ^ self ffiCall: #( uint time( NULL ) ) library: self myLibrary
]
```

Aún así la solución que proporciona uFFI es aún más limpia:

```Smalltalk
FFITutorialWithFFILibrary class >> ffiLibrary [
    ^ MyLibC
]

FFITutorial class >> ticksSinceStart [
    ^ self ffiCall: #( uint clock() )
]

FFITutorial class >> time [
    ^ self ffiCall: #( uint time( NULL ) )
]
```

