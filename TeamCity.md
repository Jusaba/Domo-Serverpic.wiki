TeamCity es una solución de integración continua de uso general.

Puede accederse a la wewb del desarrollador en https://www.jetbrains.com/es-es/teamcity/

Existen tres suscripciones para su uso, en nuestro caso nos decantamos por la opción gratuita, TeamCity Profesional. Para esta opción, el hospedaje corresponde al usuario, es decir, el equipo para soportar TeamCity Profesional es gestionado por el cliente. 

Para Serverpic, el host donde vamos a ubicar TeamCity es  lleida.jusaba.es en el puerto 8111

para la instalación del servidor se ha utilizado un contenedor docker y se ha inicializado de la siguiente forma

```
  docker run -d --name server -v /Users/oscar/teamcity/data:/data/teamcity_server/datadir \
    -v /Users/oscar/teamcity/logs:/opt/teamcity/logs  \
    -p 8111:8111 \
    jetbrains/teamcity-server
```

Aunque es posible utilizar tres agentes, de entrada utilizaremos uno solo en la misma máquina, para inicializar el contenedor se ha utilizado lo siguiente
```
  docker run -d --name teamcity-agent-instance \
   -e SERVER_URL="http://server:8111" --link server  \
   -v /var/run/docker.sock:/var/run/docker.sock  \
   -v /opt/docker/teamCity/teamcity_agent/conf:/data/teamcity_agent/conf  \
   -v /opt/docker/teamCity/teamcity_agent/serverpic:/opt/buildagent/work  \
   jetbrains/teamcity-agent

```

Antes de arrancar TeamCity es necesario conceder permisos en el contenedor del agente.
Entrar en el contenedor de la siguiente forma

```
   docker exec -it --user root teamcity-agent-instance bash
```
Dar permisos con los siguientes comandos

```
cd /var/run
chmod 777 docker.sock
```

Comproebar que el fichero **/data/teamcity_agent/conf** tiene actualizados todos los permisos 

Salir del contenedor con **Ctrl + D**

Ahora ya podemos acceder a TeamCity via web en http://lleida.jusaba.es:8111 con el usuario **admin** y el password de costumbre.

Comprobar que el Agente esta disponible, en la barra superior de la pagina aparecera un **1** en la opcion **Agents**



