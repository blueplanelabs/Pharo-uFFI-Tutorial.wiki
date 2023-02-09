El marshalling se refiere a las transformaciones de los valores de retorno de C a Pharo, pero también a las transformaciones de los valores de los argumentos de objetos Pharo a tipos C.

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
* El valor de SmallInteger en Pharo se transforma en el valor en C con un desplazamiento lógico de 1 bit hacia la izquierda. Por ejemplo, el valor 2, representado mediante 2r101, se desplazará: 2r101 >> 1, transformándose en 2r10.
* Un valor int en C (representable en 31/61 bits o menos) se transforma en un SmallInteger de Pharo desplazándolo 1 bit a la izquierda e incrementándolo en 1. P.ej: (2r10 << 1) + 1, transformando 2r10 en 2r101.





