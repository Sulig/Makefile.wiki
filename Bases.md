## Makefile, que es y para que sirve:
* Recurso Externo: https://youtu.be/jI2n8jofuRg?si=EczjNjvO0ChlgAmT <br /> (GNU Make – 1. ¿Por qué usar Make?)
<p> Usualmente para compilar y ejecutar cualquier archivo.c, escrivimos en la terminal:</p>
 
    gcc archivo.c
    ./a.out

<p> Pero podemos hacer este proceso mucho mas corto con las "reglas" de un Makefile.<br />
Por lo tanto, escriviriamos las instrucciones para compilar y ejecutar en el Makefile, y lego desde la terminal podemos poner simplemente:</p>

    make

<hr width="750px"/>

## Estructura de un Makefile:
* Recurso Externo: https://youtu.be/ZjdHm0LEUnM?si=SQLeVWWn-vibS43p <br /> (GNU Make – 2. Reglas, objetivos, dependencias)
<p> En un Makefile podemos escribir lo que se conocen como "reglas".<br />

    objetivo: dependencias #(Si es necesario)
        instrucción #Siempre precedida por una tabulación

Los posibles "objetivos" pueden ser programas, comprimidos, etc.. <br />
Por ejemplo: <br />

    a.out:
        gcc *.c #Esto crearia un a.out a partir de todos los archivos *.c

Las posibles "dependencias" pueden ser archivos que se necesiten para crear el "objetivo" <br />
Por ejemplo: <br />

    a.out: *.o #Ahora a.out depende de *.o
        gcc -o *.o #Esto crearia un a.out a partir de todos los archivos *.o

! Como a.out depende de los *.o, cuando estos cambien, se deveria crear a.out a base de los nuevos *.o <br />
*Postdata: podemos crear tambien otro objetivo que nos compile los arc.o a partir de los arc.c*
<br />

Las posibles "instrucciones" son todas las que podrías hacer normalmente en una terminal.<br />
Por ejemplo: <br />

    clean:
         /bin/rm -f *.o #Esto quitaría todos los archivos *.o

**! -> Para hacer comentarios se utiliza #**
<hr width="750px"/>

~> Siguiente: https://github.com/Sulig/Makefile/wiki/Mi-primer-Makefile