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




