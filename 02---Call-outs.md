En esta sección se describe cómo utilizar uFFI en Pharo para realizar _call-outs_, es decir, llamadas a funciones externas.

# Ejemplo función clock()

Suponemos que queremos invocar la función `clock` que forma parte de la librería estándar de C (`libc`).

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

Los `bindings` uFFI son clases y métodos que proporcionan una manera orientada a objetos de acceder a bibliotecas C, implementando el `pegamento` necesario para enlazar el mundo Pharo y el mundo C.

Para declarar este binding, creamos la clase `FFITutorial` en Pharo:

``` Smalltalk
Object subclass: #FFITutorial
	instanceVariableNames: ''
	classVariableNames: ''
	package: 'FFITutorial'
```
y un método de clase que utiliza el mensaje `ffiCall:library:` del marco uFFI para indicar la declaración de la función foránea (primer argumento) y dónde puede encontrarse (segundo argumento):

```Smalltalk
ticksSinceStart

	^ self ffiCall: #( uint clock #(  ) ) library: 'libc.dylib'
```
