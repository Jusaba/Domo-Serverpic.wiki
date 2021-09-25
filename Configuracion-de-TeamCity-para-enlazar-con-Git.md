En la pantalla principal de **TeamCity**, accedemos a **Administration** 

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/TaeamCityGitAdministration.JPG)

y desde ahí, en el menú de la izquierda vamos a **Projects** y seleccionamos **Root Project**

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/TaeamCityGitAdministration_1.JPG)


En el nuevo menú de la izquierda vamos a **Connections** y pulsamos el botón **Add Connection**

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/TaeamCityGitConnection.JPG)

Se nos abre una ventana donde en primer lugar seleccionaremos **GitHub.com** como tipo de conexión y luego rellenaremos los campos  **Client Id** y **Client Secret** con los datos que proporcionó GitHub en el momento de su configuración.

El siguiente paso es añadir el token de acceso de GitHub como un parametro denominado **GH_TOKEN**, para ello, vamos a **Parameters** y pulsamos l boton **Add new parameter**. 
 

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/TaeamCityGitParameters.JPG)

nos aparece una ventana donde ponemos el nombre de la variable **GH_TOKEN**, en el desplegable seleccionamos la opción **Configuration parameter** y por último en **value** ponemos el valor del token de GitHub y pulsamos el botón de **Save**

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/TaeamCityGitParameters_1.JPG)

Ahora ya esta TeamCity sincronizado con GitHub, podemos empezar a incluir repositorios, para ello en la opción **General Settings** pulsamos el botón **Create subproject** y si todo es correcto nos aparecerán todos los repositorios que tenemos en GitHub y podremos seleccionar cualquiera de ellos.

El siguiente y último paso consiste en desarrollar un scritp con el código necesario para compilar y distribuir entre los dispositivos una nueva versión del repositorio. Inicialmente hemos optado por crear una llamada a un **sh** incluido en el propio repositorio pero se podia heber puesto el contenido del **sh** directamente en TeamCity.

El proceso es el siguiente, En la barra de menu de la pagina principal de TeamCity, vamos a **Projects**, seleccionamos el proyecto deseado y pulsamos el botón **Edit project** situado a la derecha de la ventana. Vamos a **Build Configurations** y pulsamos el boton **Create build configuration**, 

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/TaeamCityGitBuild.JPG)

seleccionamos el repositorio sobre el que queremos hacer el **build** y cogemos las opciones por defecto, si en el repositorio existe el fichero **TeamCity.sh** seleccionaremos este para la compilación
 
 
