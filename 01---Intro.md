# ¿Qué es FFI?

FFI significa **Interfaz de Función Foránea** (_Foreign Function Interface_) y se refiere a un mecanismo que se encuentra en algunos lenguajes de programación que permite que el software escrito en dicho lenguaje pueda utilizar recursos (funciones o estructuras de datos) que fueron escritos y compilados en un lenguaje de programación diferente.

Estos recursos externos normalmente consisten en bibliotecas compartidas, que toman la forma de ficheros `.so` en Linux, ficheros `.dll` en Windows o `.dylib` en Mac OS.

# Problemática que resuelve

El uso de código externo mediante FFI es muy diferente a otras situaciones a las que estamos acostumbrados, como el "include" de código fuente, llamadas a bibliotecas de terceros o al código de las bibliotecas estándar que forman parte del entorno de desarrollo del lenguaje de programación que utilizamos. En todos estos casos, el compilador puede enlazar (_linkar_) estos diferentes códigos y estructuras de datos, ya que tienen una _interfaz binaria de aplicación_ (_Application Binary Interface_ o ABI, en inglés) compatible entre sí.

Las **ABIs** cubren aspectos como:

* Tamaño, disposición y alineamiento de los tipos de datos.
* La convención de llamada, que controla cómo se pasan los argumentos de las funciones y se recuperan los valores devueltos; por ejemplo, si todos los parámetros se pasan a la pila o si algunos parámetros pasan a los registros, qué registros se utilizan para qué parámetros de una función, y qué parámetro pasa primero a la pila, si pasa el primero o el último.
* Cómo una aplicación debería realizar llamadas al sistema del sistema operativo.
* El formato binario de los archivos objeto de las bibliotecas del programa, etc.

Cuando se pretende enlazar a recursos foráneos, que fueron construidos con un lenguaje diferente —o incluso en el mismo lenguaje, pero utilizando un compilador diferente— es posible que estos recursos no se adhieran al mismo ABI del lenguaje anfitrión y por lo tanto, los datos pueden alinearse de un modo diferente, seguir distintos convenios para realizar llamadas, ordenar los bytes de otra manera, etc. Este es el motivo por el que hay que definir esta interfaz FFI para realizar las traducciones necesarias entre los distintos ABIs y tener en cuenta todos estos detalles.

Las interfaces FFI se pueden definir para enlazar cualquier par de lenguajes diferentes; sin embargo, lo habitual es que se diseñen para interactuar con bibliotecas escritas en el lenguaje C, debido a su ubicuidad y a que la forma en que se compila este lenguaje está estandarizada.





