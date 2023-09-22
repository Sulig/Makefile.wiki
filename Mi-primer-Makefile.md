## Empezar a crear el Makefile:
* Recurso Externo: https://youtu.be/sHaL9td9hW8?si=WSDMyyUyp_wFAX2R <br /> GNU Make – 3. Mi primer Makefile
<p> Para empezar, deveriamos tener un archivo llamado "Makefile". !~ Son aceptables los nombres: "GNUmakefile", "makefile" y "Makefile"
<br /> Una vez dentro, podemos escribir nuestra primera "regla":

    #Esto compila "programa"
    programa: main.o #Reemplaza esto por tus archivos .o o por otra "Dependencia"
        gcc -o main.o #Mas todas las dependencias de esta regla.

Ya tenemos la primera regla, pero esta depende de archivos.o, si estos no existen, habra un error.
<br /> Por lo que tendremos que añadir otra "regla" para crear estos .o:

    main.o: main.c
        gcc -c main.c

~! -> Podriamos añadir mas "reglas" para cada .o, pero no es lo mas aconsejable. 
<br /> Ya que esto se conoce como: **Reglas Implicitas**
<br /> *Vease: (En Processo)*
***
Nuestro Makefile quedaria algo asi:

    #Esto compila "programa"
    programa: main.o
        gcc -o main.o

    main.o: main.c
        gcc -c main.c

<br /> Por ultimo, para ejecutar nuestra regla, llamaremos a 'make' desde una terminal y despues de make le añadiremos el nombre de nuestra regla:

    make programa

En nuestra terminal podremos ver que se crea "main.o" y luego "programa"
<br /> ~! Podemos llamar simplemente a 'make' sin especificar ninguna regla, y automaticamente ejecutara la primera regla que se encuentre en el Makefile.
***
### Reglas ficticias o sin dependencias:
Hay un tipo de "reglas" que pueden escrivirse sin dependencias, quiza solo con el objetivo de borrar todos los .o una vez ya no los necissitemos:

    clean:
        @/bin/rm -f *.o

*Postdata: el '@' dentro de una instruccion sirve para "no mostrar en si" la ejecucion en la terminal*
<br /> Ejecucion en la terminal: (Y la instruccion sin '@'):

    make clean
    /bin/rm -f *.o

<br /> Ejecucion en la terminal: (Y la instruccion con '@'):

    make clean

<br /> *.PHONY -> Vease en: (En Processo)*
***
~> Siguiente: https://github.com/Sulig/Makefile/wiki/Variables-en-Makefile