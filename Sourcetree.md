SourceTree es una interfaz gráfica para manejar repositorios **Git*.

Existe una versión para windows que puede descargarse desde  http://www.sourcetreeapp.com/

Antes de  incluir cualquier repositorio, lo primero que debemos hacer es decir a **SourceTree** que vamos a enlzar con **Github** por SSH, para ello, el menu, en la opcion **Tools**, seleccionamos **Create or import SSH Keys**, se nos abre **PuTTY Key Generator**

![](Imagenes/GitSourcetree/PuttyKeyGenerator_1.jpg)

En el Menú **Key** Seleccionamos **SSH-2 RSA key**, luego, pulsamos rl botón **Generate** y movemos el raton por la zona vacia hasta que finaliza el proceso de generación.

![](Imagenes/GitSourcetree/PuttyKeyGenerator_2.jpg)

Salvamos la clave publica y privada dando a los botones correspondientes en **c:/Users/NuestroUsuario/.ssh**

Ahora, debemos registrar la clave publica en **GitHub** para que **SourceTree** pueda acceder, para ello, en **Github** , accedemos a **Settings** en el menu de usuario 

![](Imagenes/GitSourcetree/go-to-github-settings.jpg)

Vamos a **SSH and GPG keys** y añadimos una clave nueva con **New SSH key**

![](Imagenes/GitSourcetree/Github_ssh-and-gpg-keys.jpg)

Le ponemos un titulo a la clave y copiamos la información relejada en la ventana **Public Key...**  de **PuTTY** en la ventana **Key** de **Gitub**

![](Imagenes/GitSourcetree/AddNewSSHKey.jpg)

Pulsamos **Add SSH key** y ya está incorporada la clave publica en **Github**

Por último, tenemos que decir  a **SorcTree** que debe utilizar SSH para comunicarse con **Github** y hay que indicarle donde está la calve privada que debe  utilizar ( la generada y salvada con PuTTY en un  paso anterior). Para este paso, debemos ir a la opcion **Options** del menú **Tools**. En la pestaña  **General** en el apartado **SSH Client Configuration** indicaremos donde se encunetra la clave e indicaremos que es un cliente **Putty/Plink**

![](Imagenes/GitSourcetree/SourceTreeSSHClient.jpg)

Con esto ya tenemso establecido la consxión SSH entre **SourceTree** y **Github**



Para enlazarlo con **Github** procederemos de la siguiente forma.

En primer lugar 'clickamos' en el signo **+** que está a la derecha de las pestañas de los distintos repositorios

![](Imagenes/GitSourcetree/SourceTreeNew.jpg)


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

Por contra, los números con flecha hacia arriba, son actualizaciones en local pendientes de sincronizar en **Github**,  se debe pulsar **Push** para actualizar Github con los cambios en nuestro equipo.

Volvemos a nuestro repositorio recien creado. Ponemos en el directorio **Pueba** los ficheros de uno de nuestros dispositivos, vamos a **SourceTree** y veremos todos los ficheros añadidos a la carpeta en la ventana **Unstaged files**

![](Imagenes/GitSourcetree/ActualizaRepositorio_1.jpg)

Marcamos los ficheros que queremos sincorinzar y pulsamos **Stage Selected**, si lo que deseamos es selccionar todos, pulsamos **Stage All**. En el cuadro **Commit** ponemos el comentario que deseemos para identificar la actualización ( en este caso pondremos'Inicio repositorio' por ser la primera actualización ), checqueamos **Push changes inmediately to** para que se actualice Github una vez pulsemos **Commit**.

Pulsamos **Commit** y se inicia el proceso de actualización de **Github**

![](Imagenes/GitSourcetree/ActualizaRepositorio_2.jpg)

Ahora la ventana **File Status** qyeda en blanco puesto que no hay diferencias entre Github y el repositorio local.

Si vamos a la ventana **History** veremos el historico de actualizaciones del repositorio con todos los cambios en los ficheros actualizados

![](Imagenes/GitSourcetree/ActualizaRepositorio_2.jpg)

Ahora, caulquier cambio que hagamos en cualquier fichero sincronizado, nos aparecera en la ventana de **File Status** y como en la actualización inicial, marcamos los ficheros a sincronizar, pulsamos **Stage Selected**, comentamos el Commit y pulsamos **Commit**, el historico reflejara los cambios realizados.

Entre los ficheros sincronizados, hemos incluido uno denominado **.gitignore**, este fichero indica a **Git** que ficheros no debe contemplar para actualizar el repositorio, esos ficheros simplemente son ignorados. Un fichero **.gitignore** podria ser el siguiente


```
*.bin
*.pdsbak
*.workspace
*.DO
*.EDF
*.sts
*.rte
*.elf
*.map
build/esp8266.esp8266.nodemcuv2/Pir.ino.elf
build/esp8266.esp8266.nodemcuv2/Pir.ino.map
```

Con este fichero se ignoran todos los ficheros con las extensiones detalladas y ademas los ficheros resultados de la compilación en unos directorios determinados

