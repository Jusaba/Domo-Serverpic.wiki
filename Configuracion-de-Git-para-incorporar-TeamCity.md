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

Pulsamos **Update aplication** y con esto se finaliza la configuración de Git para enlazarlo con teamCity.

Ahora ya solo falta la configuracion de [TeamCity](https://github.com/Jusaba/Domo-Serverpic/wiki/Configuracion-de-TeamCity-para-enlazar-con-Git) 
