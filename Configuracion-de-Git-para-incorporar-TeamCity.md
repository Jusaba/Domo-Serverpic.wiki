Para enlazar TeamCity con GitHub es necesario configurar ambas aplicaciones.
Para conficurar GitHub, vamos a la opción **Settings**

![](Imagenes/TeamCityGit/GitTeamCitySetting.jpg)

Ahora se debe seleccionar **Developer settings**

![](Imagenes/TeamCityGit/GitTeamCityDeveloper.jpg)

Clikamos ahora en **OAut Apps** y pulsamos **New OAut App**

![](Imagenes/TeamCityGit/GitTeamCityOAutApps.jpg)

Registramos la nueva aplicación con los siguiente datos

![](Imagenes/TeamCityGit/GitTeamCityRegisterNewOAutApps.jpg)

Una vez pulsado el botón de registro aparece una nueva pantalla con un **id**, entonces pulsamos el botón **Generate a new client secret**. Los datos de **id** y **Client secret** son dos datos que necesitaremos incorporar en **Team City**
![](Imagenes/TeamCityGit/GitTeamCityRegisterNewOAutApps_1.jpg)

Pulsamos **Update aplication** y pasamos al sigiuente paso que es obtener un **Token** para permitir que **TemCity** acceda a **GitHub**  .

Desde el menu **Developer settings**

![](Imagenes/TeamCityGit/GitTeamCityDeveloper.jpg)

Seleccionamos ahora la opción **Personal access tokens**

![](Imagenes/TeamCityGit/GitTeamCityGenerateToken.jpg)

Pulsamos el boton **Generate New Token** y nos aparece una ventana para generar el Token, en esa ventana ponemos una referencia para el Token ( Por ejemplo Token TeamCity), le decimos que no expire y autorizamos todos los permisos

![](Imagenes/TeamCityGit/GitTeamCityGenerateToken_1.jpg)

Pulsamos el boton **Generate Token**

![](Imagenes/TeamCityGit/GitTeamCityGenerateToken_2.jpg)

La siguiente pantalla es la presentación de la clave **Token** que necesitaremos para configurar TeamCity.

![](Imagenes/TeamCityGit/GitTeamCityGenerateToken_3.jpg)

Ahora debemos configurar [TeamCity](https://github.com/Jusaba/Domo-Serverpic/wiki/Configuracion-de-TeamCity-para-enlazar-con-Git) 
