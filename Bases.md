## Que es un Makefile y para que sirve?
<p> Usualmente para compilar y ejecutar cualquier archivo.c, escrivimos en la terminal:</p>
 
    gcc archivo.c
    ./a.out

<p> Pero podemos hacer este proceso mucho mas corto con las "instrucciones" de un Makefile.<br />
Por lo tanto, escriviriamos las instrucciones para compilar y ejecutar en el Makefile, y lego desde la terminal podemos poner simplemente:</p>

    make

<hr width="750px"/>

## Entrañas de un Makefile:
En un Makefile podemos escribir lo que se conocen como "instrucciones".<br />

    target: dependencias #(Si es necesario)
        instrucción #Siempre precedida por una tabulación

<p>Las posibles "instrucciones" son todas las que podrías hacer normalmente en una terminal.<br />
Por ejemplo:</p>

    clean:
         /bin/rm -f *.o #Esto quitaría todos los archivos *.o

**! -> Para hacer comentarios se utiliza #**

