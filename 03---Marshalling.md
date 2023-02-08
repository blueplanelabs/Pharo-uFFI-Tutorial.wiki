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
