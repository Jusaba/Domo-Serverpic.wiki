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

