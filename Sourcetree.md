SourceTree es una interfaz gráfica para manejar repositorios **Git*.

Existe una versión para windows que puede descargarse desde  http://www.sourcetreeapp.com/

Para enlazarlo con **Github** procederemos de la siguiente forma.

En primer lugar 'clickamos' en el signo **+** que está a la derecha de las pestañas de los distintos repositorios

<<<<<<< HEAD
![](Imagenes/GitSourcetree/SourceTreeNew.jpg)
=======
![](Imagenes/GitSourcetree/GitupNew.jpg)
>>>>>>> 9b6d985a9edfaba942abd2ef88e7386ab0347565


Nos aparece la ventana **Local repositories** y en ella, vamos al boton **Clone**

![](Imagenes/GitSourcetree/SourceTreeClone_1.jpg)


Nos aparece la pantalla **Clone** y debemos rellenar los siguientes campos

    - Source Path/URL.- Origen de los datos de **Github**, ahi debemos poner el acceso **SSH**  que obtuvimos del repositorio que habíamos creado en **Github**
    
    - Destination Path.- Un directorio donde vamos a poner los ficherso a sincronizar con **Github**. Inicalmente debe estar vacio

    - Name.- El nombre que le queremos dar al repositorio dentro de SourceTree, por defecto, es el mismo nombre que el directorio

Para finalizar, clickamos el boton **Clone**

![](Imagenes/GitSourcetree/SourceTreeClone_2.jpg)

Ya está **SourceTree** enlazado con el repositorio pruieba de **GitHub**

![](Imagenes/GitSourcetree/SourcetreeRepositorio.jpg)


En la imagen se puede ver que SourceTree tiene distintos repositorios sincronizados y para cada uno existe una pestaña.

Los números con flecha hacia abajo en algunas de las pestañas indican actualizaciones pendiente en este terminal. Se han hecho modificaciones desde otro ordenador y se deben actualizar en este, para ello, nos ponemos en la pestaña del repositorio que queremos actualizar y clickamos el boton **pull**

Volvemos a nuestro repositorio recien creado. Ponemos en el directorio **Pueba**, los ficheros de uno de nuestros dispositivos
