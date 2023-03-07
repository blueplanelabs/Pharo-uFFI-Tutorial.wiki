El _marshalling_ se refiere a las transformaciones de los valores de retorno de C a Pharo, pero también a las transformaciones de los valores de los argumentos recibidos por métodos de objetos Pharo a tipos C.

# Ejemplo de función con argumento

Vamos a crear un binding para la función `abs` también declarada en la biblioteca `libc`:

```Smalltalk
FFITutorialWithFFILibrary class >> abs: anInteger [
    ^ self ffiCall: #( int abs ( int anInteger ) )
]
```

Para facilitar la construcción del binding con argumentos, uFFI asociará automáticamente los parámetros del método de binding con aquellos parámetros de la función foránea que tengan el mismo nombre.

Podemos comprobar que funciona el nuevo binding:

```Smalltalk
FFITutorialWithFFILibrary abs: -42 
=> 42
```

# Marshalling

Del ejemplo anterior podríamos deducir que uFFI copia directamente el valor del parámetro Pharo a C; sin embargo, las representaciones internas en Pharo y C son diferentes, con lo que el marshalling no es tan directo. Cada transformación tipo-a-tipo tiene unas reglas específicas que uFFI sigue para mantener una correcta representación.

## De Pharo a C (demarshalling)

### Ejemplo SmallInteger en Pharo -> int en C

Por motivos de eficiencia, Pharo representa los `SmallInteger` como valores binarios directamente, en lugar de comno punteros a objetos en el heap de memoria. Para distinguirlos del resto de punteros a objetos, Pharo marca estos valores con un bit extra. Por ejemplo, el valor 2 es representado en binario como 2r10; sin embargo, en Pharo se le añade un 1 como bit menos significativo (LSB), con lo que internamente se representa como 2r101. Como todos los objetos en Pharo están alineados cada 32 bits, sus direcciones serán siempre pares y tendrán como LSB un 0, con lo que esta estrategia es fiable para distinguir los SmallInteger del resto de objetos (este es el motivo de que en Pharo un SmallInteger sea de 31 bits en lugar de 32, o en imágenes de 64 bits sean de 61 bits).

Esta representación interna de Pharo require que uFFI transforme entre SmallInteger de Pharo e int en C con las siguientes reglas:
* El valor de SmallInteger en Pharo se transforma en el valor en C con un desplazamiento lógico de 1 bit hacia la derecha. Por ejemplo, el valor 2, representado mediante 2r101, se desplazará: 2r101 >> 1, transformándose en 2r10.
* Un valor int en C (representable en 31/61 bits o menos) se transforma en un SmallInteger de Pharo desplazándolo 1 bit a la izquierda e incrementándolo en 1. P.ej: (2r10 << 1) + 1, transformando 2r10 en 2r101.

### Reglas de demarshalling

Cuando uFFI convierte de objetos Pharo a tipos C decide las reglas de transformación empleadas en tiempo de ejecución en base a la clase del objeto Pharo y al tipo C declarado en el binding.

En nuestro ejemplo del binding `abs:` las reglas que aplica son las siguientes:

* SmallIntegers en imágenes de 32 bits son transformados directamente en ints, ya que 31 bits pueden expresarse siempre en 32 bits y no hay posibilidad de overflow.

```Smalltalk
FFITutorial abs: -42.
=> 42

FFITutorial abs: SmallInteger maxVal negated.
=> 1073741823
```
* SmallIntegers en imágenes de 64 bits pueden desbordar al convertirse a int en C (siguen siendo de 32 bits en la mayoría de hosts de 64 bits), con lo que son truncados por uFFI. Como el `maxVal` de 64 bits en Pharo SmallInteger son 60 bits a `1` (más un bit de signo), uFFI lo trunca a 32 bits a `1`, que en C es el complemento a 2 del valor -1.

```Smalltalk
FFITutorial abs: SmallInteger maxVal negated.
=> 1
```

* LargeIntegers en Pharo tienen precisión "infinita" (no tienen `maxVal`), con lo que no existe un tipo correspondiente en C y uFFI lanzá un error.

```Smalltalk
FFITutorial abs: SmallInteger maxVal * -10.
=> Error: Could not coerce arguments
```

* Los Pharo floats son truncados para producir un valor entero:

```Smalltalk
FFITutorial abs: Float pi.
=> 3
```

* Sin embargo, si los valores de float son demasiado grandes para 32 bits, entonces se pueden producir resultados extraños debidos a la _coercion_:

```Smalltalk
FFITutorial abs: SmallInteger maxVal * Float pi.
=> -2147483648 "in 32-bit Pharo images"

FFITutorial abs: SmallInteger maxVal * Float pi.
=> 2007355392 "in 64-bit Pharo images"
```

* Otros objetos Pharo que son incompatibles con el tipo C son rechazados y lanzan una excepción:

```Smalltalk
FFITutorial abs: Object new.
=> Error: Could not coerce arguments
```

# Marshalling de C a Pharo

En este caso, uFFI sólo se basa en la declaración del tipo de retorno del binding y transforma el valor de C en la clase más cercana en Pharo:

* Un int en C es transformado en un SmallInteger o Large(Positive|Negative)Integer en Pharo, dependiendo del tamaño y del signo.
* Un float o double en C es transformado en un Float en Pharo.

# Bindings de argumentos de funciones

Además de utilizar como argumentos los parámetros del método de binding, existen otras opciones:


## Objetos literales

uFFI soporta el uso de argumentos literales en la declaración de funciones C. 

Por ejemplo, si quisiéramos definir una variante de `abs:` que retorne el valor absoluto de -42 podríamos definir el binding de este modo:

```Smalltalk
FFITutorialWithFFILibrary class >> absMinusFortyTwo [
^ self ffiCall: #( int abs ( int -42 ) )
]
```

## Variables de clase

```Smalltalk
Object subclass: #FFITutorialWithFFILibrary
	instanceVariableNames: ''
	classVariableNames: 'MagicNumber'
	package: 'FFITutorial'

FFITutorialWithFFILibrary class>>initialize

	"Set this to -42 because.. Life, the Universe, and Everything."
	MagicNumber := -42

FFITutorialWithFFILibrary class>>absMagicNumber

	^ self ffiCall: #( int abs #( int MagicNumber ) )
```

## Shared Pools

Al igual que con las variables de clase, uFFI se integra igualmente con variables definidas en `shared pools`:

```Smalltalk
SharedPool subclass: #FFITutorialPool
...
classVariableNames: 'MagicNumber'
...

FFITutorialPool class >> initialize [
    "Set this to -42 because.. Life, the Universe, and Everything."
    MagicNumber := -42.
]

Object subclass: #FFITutorialWithFFILibrary
...
poolDictionaries: 'FFITutorialPool'
...

FFITutorialWithFFILibrary class >> absMinusFortyTwo [
    ^ self ffiCall: #( int abs ( int MagicNumber ) )
]
```


## Variables de instancia

También es posible utilizar los valores de las variables de instacia como argumentos de las funciones. 

Por ejemplo:

```Smalltalk

Object subclass: #FFITutorialWithFFILibrary
	instanceVariableNames: 'valor'
	classVariableNames: ''
	poolDictionaries: 'FFITutorialPool'
	package: 'FFITutorial'

FFITutorialWithFFILibrary>>ffiLibrary
	^ MyLibC

FFITutorialWithFFILibrary>>initialize
	valor := -10

FFITutorialWithFFILibrary>>absValor
	^ self ffiCall: #( int abs #( int valor ) )
```

# Marshalling de punteros en C

uFFI soporta punteros en C introduciendo el objeto _ExternalAddress_ que representa una dirección de memoria: desde NULL hasta 2^32 o 2^64, en imágenes de 32 bits y 64 bits, respectivamente.

Ejemplo con la función `malloc`:

```Smalltalk
FFITutorialWithFFILibrary class>>malloc: aSize
	^ self ffiCall: #( void * malloc #( size_t aSize ) )
```

Podemos intentar reservar un buffer de memoria en el heap de 64 bytes:

```Smalltalk
FFITutorialWithFFILibrary malloc: 64
=> a ExternalAddress
```

Mientras que si tratamos de reservar más memoria de la disponible obtendremos un puntero NULL:

```Smalltalk
FFITutorialWithFFILibrary malloc: SmallInteger maxVal
=> 16r00000000
```

Los punteros, además de resultados de las funciones, pueden usarse como argumentos de las mismas.

Por ejemplo, la función `free` recibe un puntero a una zona de memoria (que ha de haberse reservado con `malloc`) y libera esa reserva de memoria:

```Smalltalk
FFITutorialWithFFILibrary class>>free: anExternalAddress
	^ self ffiCall: #( void free #( void * anExternalAddress ) )
```

y podemos usarlo de este modo:

```Smalltalk
anExternalAddress := FFITutorialWithFFILibrary malloc: 128.

FFITutorialWithFFILibrary free: anExternalAddress.
```

## Argumentos opcionales, puntero NULL y nil

En C es habitual utilizar el puntero `NULL` en funciones que reciben argumentos opcionales.

Este puntero se puede obtener fácilmente en Pharo mediante:

```Smalltalk
ExternalAddress null
=> 16r00000000
```

Por ejemplo, la función C `realloc` recibe 2 argumentos: el primero un puntero a una zona de memoria reservada previamente y el segundo el tamaño al que se va a intentar expandir dicha zona. Si como primer argumento se pasa un puntero NULL entonces funciona como la función `malloc`. 

Definamos su binding en Pharo:

```Smalltalk
FFITutorialWithFFILibrary class>>realloc: anExternalAddress toSize: aSize
	^ self ffiCall:
		  #( void * realloc #( void * anExternalAddress , size_t aSize ) )
```

Si queremos usarlo para reservar un buffer de memoria nuevo, podemos obtener el puntero NULL de este modo:

```Smalltalk
FFITutorialWithFFILibrary realloc: ExternalAddress null toSize: 64
```

Pero también podemos pasar directamente el `nil` de Pharo y uFFI realizará el marshalling al puntero NULL:

```Smalltalk
FFITutorialWithFFILibrary realloc: nil toSize: 64
```

# Reglas de marshalling de los objetos básicos de Pharo

Los objetos básicos de Pharo (integers, floats, strings, boolean, characters) se representan en memoria de manera diferente a como lo hacen en C. Es más, algunos de ellos no se pueden representar fácilmente en el otro lenguaje. Por ejemplo, en Pharo los enteros pueden tener cualquier precisión, mientras que en C existe desbordamiento y son truncados.


## Enteros

Los tipos enteros del lenguaje (`short`, `int` y sus versiones sin signo y largas) tienen un tamaño prefijado. Por ejemplo, en el caso de `int` será de 32 bits en una máquina de 32 bits y de 64 bits en una máquina de 64 bits. Los valores que no pueden ser representados en estos tamaños simplemente son truncados.

Para ilustrar este comportamiento podemos ver cómo funcionan las siguientes funciones C:

```C
void overflowing_int(){
    int input=INT_MAX;
    printf("Overflowing int: %d + 1 = %d\n", input, input + 1);
}

void overflowing_uint(){
    unsigned int input=UINT_MAX;
    printf("Overflowing unsigned int: %u + 1 = %u\n", input, input + 1);
}
```

Si ejecutamos estas funciones obtendremos los siguientes resultados:

```
Overflowing int: 2147483647 + 1 = -2147483648
Overflowing unsigned int: 4294967295 + 1 = 0
```

A diferencia de C, en Pharo los enteros tienen un almacenamiento con un tamaño que se decide dinámicamente para acomodar el valor que se quiere representar. Por ejemplo, `SmallInteger` se usa para los valores enteros que se pueden representar con 31 bits en máquinas de 32 bits o con 61 bits en máquinas de 64 bits. Una vez se supera ese valor, se utiliza la clase `Large(Positive|Negative)Integer` para representar esos valores que requieren de un almacenamiento mayor.

Esto puede constatarse evaluando la siguiente expresión en Pharo:

```Smalltalk
(SmallInteger maxVal + 1) class
=> LargePositiveInteger
``` 

Aunque en el caso de los enteros uFFI se ocupará de realizar las transformaciones necesarias, es importante que el desarrollador tenga cuidado al intercambiar valores enteros entre Pharo y C, teniendo presente lo siguiente:

* Es importante definir los tipos del resultado o de los argumentos como `int` sólo si coinciden con el tipo utilizado por la biblioteca C. Por ejemplo, no tratar un `long` como `int` o un entero sin signo como uno con signo.
* Asegurarse que los valores enteros en Pharo usados como argumentos encajarán en el tipo del argumento porque de lo contrario serán truncados.

## Números en punto flotante

Los números en punto flotante se representan en C con los tipos `float` o `double`. Ambos tipos tienen una precisión limitada, siendo el primero un tipo que representa un número en punto flotante de precisión simple y el segundo un número en punto flotante de precisión doble.

Ejecutando el siguiente código C podemos comprobar como se pierde precisión en cada uno de estos dos tipos C:

```C
void printFloatingPointNumbers(){
    //Both floating point numbers should have the same value
    float x = 3.141592653589793238;
    double y = 3.141592653589793238;
    printf("Float is: %20.18f\n", x);
    printf("Double is: %20.18f\n", y);
}
```

El ejemplo anterior genera el siguiente resultado:

```
Float is: 3.141592741012573242
Double is: 3.141592653589793116
```

Se puede apreciar que ambos tipos pierden precisión, si bien, el tipo `float` pierde más precisión que el `double`.

En Pharo los números de punto flotante son de precisión doble.

En este caso, uFFI se ocupará de realizar las siguientes transformaciones:

* Si un valor float en Pharo se usa con un argumento de tipo `double` en C, entonces su valor se copiará tal cual.
* Si un valor float en Pharo se usa con un argumento de tipo `float` en C, el valor de Pharo se convierte previamente a una precisión simple.
* Los valores float retornados por una función en C serán convertidos a la precisión doble que se utiliza en Pharo. Si el tipo utilizado en C es `float` entonces se añadirán digitos de "ruido" para completar su representación.

## Caracteres

En C los caractéres se representan mediante el tipo `char`. Por motivos históricos (C precede a la definición de estándares como Unicode) este tipo representa un valor numérico que se almacena en un byte y representa los valores de un carácter ASCII. Sin embargo, muchos idiomas tienen más caracteres de los que pueden representarse en un byte.

En el caso de Pharo, los caracteres se representan mediante el valor numérico (_codepoint) que les asigna el estándar Unicode.

Las reglas de _marshalling_ que aplica uFFI en estos casos son las siguientes:

* Cuando se envía un valor Pharo a un argumento de tipo `char` se trunca el valor de su _codepoint_ para almacenarse en un byte.
* Los valores `char` devueltos por una función C se interpretan como un caracter en Pharo con dicho valor como _codepoint_.

En consecuencia hay que tener atención a cómo utiliza la biblioteca C esos valores `char`, ya que los códigos ASCII no coinciden necesariamente con los de Unicode (tan sólo en sus primeros 127 valores).

## Booleans

Desde el estándar C99 existe el tipo `bool` en C que soporta los valores `true` y `false` definidos en `stdbool.h`.

Los valores boolean en Pharo se representan directamente en C si se utiliza el tipo `bool` en la definición del _binding_.

Por ejemplo:

En C:
```C
void printBoolean(bool b) {
    printf("Boolean: %d\n", b);
}
```

En Pharo:
```Smalltalk
FFITutorial class >> printBoolean: b
    ^ self ffiCall: #( void printBoolean ( bool b ) )
````

# Tipos de datos predefinidos

Para facilitar la especificación de las llamadas (_call-out_) a C, uFFI ha definido tipos de datos predefinidos para todos los tipos estándar y también algunos alias que permiten definir las llamadas copiando la _firma_ de las funciones C.

## Enteros de tamaño fijo

Se define el siguiente conjunto de tipos enteros de tamaño fijo, independientemente de la plataforma:

```
Type   Byte Size  Signed
------------------------
int8      1         Yes
int16     2         Yes
int32     4         Yes
int64     8         Yes
uint8     1         No
uint16    2         No
uint32    4         No
uint64    8         No
```

## Tipos de punto flotante

```
Type      IEEE-754    Mantissa    Exponent    Common Name
------------------------------------------------------------------
float16   binary16     11 bits     5 bits      Half Precision
float32   binary32     24 bits     8 bits      Single Precision
float64   binary64     53 bits    11 bits      Double Precision
float128  binary128   113 bits    15 bits      Quadruple precision
```

## Tipos dependientes de la plataforma

Los siguientes tipos son definidos en función de la plataforma:

```
Type    32 bits size    Windows (64 bits)   Linux (64 bits)   OS X (64 bits)
----------------------------------------------------------------------------
size_t       4               8                   8                  8
long         4               4                   8                  8
ulong        4               4                   8                  8
```

## Alias

Para facilitar que se puedan copiar y pegar las definiciones de las funciones C como especificación del _binding_, uFFI define el siguiente conjunto de alias de tipos de datos comúnmente empleados a tipos FFI:

```
Alias         Target Type
--------------------------
unsignedByte   uint8
unsignedChar   uint8
uchar          uint8
byte           uint8
sbyte          int8
schar          int8
signedByte     int8
signedChar     int8
unsignedShort  uint16
ushort         uint16
short          int16
signedShort    int16
uint           uint32
int            int32
signedLong     int32
unsignedLong   uint32
longlong       int64
ulonglong      uint64
shortFloat     float16
float          float32
double         float64
```




