En Serverpic, para deposito de los repositorios vamos a utilizar **gitub** 

Partimos de que tenemos una cuenta creada, en nuestro caso, tenemos una cuanta denominada **jusaba**.

Para la gestión de **git** en local nos hemos decantado por **Sourcetree**.

En los siguientes apartados se va a detallar como crear un repositorio en la cuenta de **github** y como se va a enlazar con **sourcetree** para ir actualizando el repositorio desde calquier ordenador pero antes, es necesario unos pasos previos de configuración.

## Configuración previsa Github <-> SourceTree 🛠️

Antes de  incluir cualquier repositorio, lo primero que debemos hacer es decir a **SourceTree** que vamos a enlzar con **Github** por SSH, para ello, el menu, en la opcion **Tools**, seleccionamos **Create or import SSH Keys**, se nos abre **PuTTY Key Generator**

![](Imagenes/GitSourcetree/PuttyKeyGenerator_1.jpg)

En el Menú **Key** Seleccionamos **SSH-2 RSA key**, luego, pulsamos el botón **Generate** y movemos el raton por la zona vacia hasta que finaliza el proceso de generación.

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
y pasamos a crtear y sincronizar nuestro primer repositorio.