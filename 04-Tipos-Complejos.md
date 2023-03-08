uFFI también soporta el uso de tipos de datos complejos, creados a partir de los tipos básicos que hemos visto en la sección anterior.

## Alias de tipos

El alias de un tipo de datos es un nombre alternativo para un tipo definido por el usuario. 

Estos alias pueden ser útiles para **mejorar la legibilidad** creando tipos específicos del dominio del problema. Por ejemplo, `age` como alias de `unsigned int`.

Por otro lado, las bibliotecas de código que queramos usar pueden definir sus propios alias de tipos, con lo que podemos disponer de los mismos alias en Pharo pueden facilitar la escritura de los _bindings_ de FFI.

### Ejemplo de alias

En uFFI definimos los alias como variables de clase, del siguiente modo:

```Smalltalk
Object subclass: #FFITutorialWithFFILibrary
	instanceVariableNames: ''
	classVariableNames: 'Age'
	package: 'FFITutorial'

FFITutorialWithFFILibrary class>>initialize
	Age := #uint

absWithAge: n

	^ self ffiCall: #( Age abs #( Age n ) )
```

### Uso de pools compartidos

En uFFI los bindings pueden concentrarse en una única clase o disponerse en varias de ellas. Por este motivo, puede ser útil disponer todos los alias de tipos en un _shared pool_ de manera que puedan usarse desde todas las clases con _bindings_.

Un típico uso sería definir todos los alias en una clase `MyLibraryTypes` del siguiente modo:

```Smalltalk
Object subclass: #FFITutorialTypes
    instanceVariableNames: ''
    classVariableNames: 'Age'
    package: 'FFITutorial'

FFITutorialTypes class >> initialize
    Age := #uint
``` 

Y después importar esa clase como shared pool en las clases con nuestros _bindings_ FFI:

```Smalltalk
Object subclass: #FFITutorialWithAliases
	instanceVariableNames: ''
	classVariableNames: ''
	poolDictionaries: 'FFITutorialTypes'
	package: 'FFITutorial'
```

## Vectores

Pendiente.

## Estructuras

Pendiente.

## Enumeraciones

Pendiente.

## Uniones

Pendiente.