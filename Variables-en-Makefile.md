## Como escrivir "variables" y usarlas dentro de tu Makefile:
* Recurso Externo: https://youtu.be/Dncamwu5bzo?si=cODDTi7D0MH-EYRQ <br /> GNU Make – 4. Expansión de variables
### Declarar Variables
<p> Podemos utilizar "Variables" dentro de un Makefile, tanto para asignar un valor, como un archivo.
<br /> Y luego usar el nombre de la variable en una regla, dependencia y/o instrucccion!.

<p> Para declarar una variable en Makefile:

    VAR = archivo.o #o lo que tu quieras!

~ --- ~
<br /> Normalmente sus nombres suelen ser siempre todo en mayuscula, pero se pueden poner tambien en minuscula
<br /> Aunque eso es a gusto del criterio de cada persona o modo de trabajar. <br /> 
~ --- ~
<p> Entonces, podemos usar una variable llamada "OBJ" para guardar todos los nombres de archivo.o, tal que asi:

    OBJ = main.o #mas los otros archivos

***
### Usarlas dentro del Makefile
<p> Para usarlas, simplemente devemos escrivir en el lugar donde queramos usarlas: **$(VAR)**
<br /> Ejemplo:

    programa: $(OBJ)
        gcc -o $(OBJ)

El codigo podria quedaria algo asi:

    OBJ = main.o #mas los otros archivos.o
    programa: $(OBJ)
        gcc -o $(OBJ)

    main.o: main.c
        gcc -c main.c

***
### Mas sobre variables
Podemos agregar variables dentro de otras variables, como por ejemplo:

    x = hola
    y = $(x) Adios

Si llamaramos a 'y' en una instruccion, podriamos ver "hola Adios"

    llamar:
        echo: $(x)
        echo: $(y)

-> Salida: 

    echo hola
    hola
    echo hola Adios
    hola Adios

*Postdata: el '@' dentro de una instruccion sirve para "no mostrar en si" la ejecucion en la terminal*
Por lo tanto, si no queremos que nos enseñe que 'make' esta ejecutando "echo hola", escriviremos '@' delante de la instruccion, tal que asi:

    llamar:
        @echo: $(x)
        @echo: $(y)

-> Salida: 

    hola
    hola Adios

***
### Variables Recursivas y Expansivas:
**Recursivas**
<br /> Esto es mejor verlo con un ejemplo:

    x = hola
    y = $(x) Adios
    x = Adios

    llamar:
        @echo: $(x)
        @echo: $(y)

-> Salida: 

    Adios
    Adios Adios

**Expansivas**
<br /> Expande el valor de 'y' con la primera definicion de 'x':

    x = hola
    y ::= $(x) Adios
    x = Adios

    llamar:
        @echo: $(x)
        @echo: $(y)

-> Salida: 

    Adios
    hola Adios

***
~> Siguiente: