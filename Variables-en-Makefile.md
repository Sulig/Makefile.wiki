## Como escrivir "variables" y usarlas dentro de tu Makefile:
* Recurso Externo: https://youtu.be/Dncamwu5bzo?si=cODDTi7D0MH-EYRQ <br /> GNU Make – 4. Expansión de variables
### Declarar Variables ->
<p> Podemos utilizar "Variables" dentro de un Makefile, tanto para asignar un valor, como un archivo.
<br /> Y luego usar el nombre de la variable en una regla, dependencia y/o instrucccion!.

<p> Para declarar una variable en Makefile:

    VAR = archivo.o #o lo que tu quieras!
    #Normalmente sus nombres suelen ser siempre todo en mayuscula

Entonces, podemos usar una variable llamada "OBJ" para guardar todos los nombres de archivo.o, tal que asi:

    OBJ = main.o #mas los otros archivos

### Usarlas dentro del Makefile ->
<p> Para usarlas, simplemente devemos escrivir en el lugar donde queramos usarlas: **$(VAR)**
<br /> Ejemplo:

    programa: $(OBJ)
        gcc -o $(OBJ)

El codigo entero quedaria algo asi:

