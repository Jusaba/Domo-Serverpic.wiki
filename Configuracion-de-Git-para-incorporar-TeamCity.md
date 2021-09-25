Para enlazar TeamCity con GitHub es necesario configurar ambas aplicaciones.
Para conficurar GitHub, vamos a la opción **Settings**

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/GitTeamCitySetting.JPG)

Ahora se debe seleccionar **Developer settings**

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/GitTeamCityDeveloper.JPG)

Clikamos ahora en **OAut Apps** y pulsamos **New OAut App**

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/GitTeamCityOAutApps.JPG)

Registramos la nueva aplicación con los siguiente datos

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/GitTeamCityRegisterNewOAutApps.JPG)

Una vez pulsado el botón de registro aparece una nueva pantalla con un **id**, entonces pulsamos el botón **Generate a new client secret**. Los datos de **id** y **Client secret** son dos datos que necesitaremos incorporar en **Team City**
![](https://s3.amazonaws.com/bucket.jusaba.imagenes/TeamCityGit/GitTeamCityRegisterNewOAutApps_1.JPG)

Pulsamos **Update aplication** y con esto se finaliza la configuración de Git para enlazarlo con teamCity.

Ahora ya solo falta la configuracion de [TeamCity](https://github.com/Jusaba/Domo-Serverpic/wiki/Configuracion-de-TeamCity-para-enlazar-con-Git) 
