Un componente de la infrastructura fundamental es el **Servidor de DNS**
Como se detalló cuando se describió el principio de funcionamiento de Serverpic V1, la dirección **IP** de **mundo** va cambiando y va adoptando de forma ciclica cada una de las direeciones de los distintos servidores que soportan el **mundo**.
Representamos de nuevo graficamente el sistema

![RedServidores_1.png](Imagenes/RedServidores_1.png)

Cuando el sistema arranca, el mundo **micasa.serverpic.es** adopta la dirección **Ip** de **Serverpic_1.com**, al cabo de un tiempo, se cambia la dirección del mundo por la del servidor **Serverpic_1.com** y así sucesivamente hasta que adopta la direccion de **Serverpic_N.com** ,completando así un ciclo entero de todos los servidores y volviendo a repetir el ciclo de forma indefinida.

En este sistema juega un papel imprescindible el **servidor de DNS**  

El **servidor de DNS**  se soporta en **minidyndns** de **arkanis**. Para detalles de este software se puede acceder al repositorio en https://github.com/arkanis/minidyndns .

Hay dos servidores que se habilitan como **servidor de DNS**, para nuestro ejemplo **dns1.com** y **dns2.com**. 

Una vez instalado copiamos los ficheros **config.example.yml** y **db.example.yml** a **config.yml** y **db.yml**

Ahora, para configurar el servidor lo primero es decirle que dominio vamos a utilizar, para eso, accedemos a **config.yml** y  ponemos nuestro dominio **serverpic.es**

    # The domain hosted by this DNS server. It will only reply to requests
    # regarding subdomains of this domain. Everything is ignored completely.
    domain: serverpic.es

Luego tendremos que poner el puerto por el que accederemos mediante http al servidor, en nuestor caso **8001**

    # IP and port the HTTP server runs on
    http:
      port: 8001
      ip: 0.0.0.0

Por último se puede actualizar el mail del admisnitrador del servidor

En **db.yml** se deben registrar los host que van a utilizar el servidor, en nuesto caso, el mundo **micasa.serverpic.es** lo deberíamos registrar de la siguiente forma
    picservertest:
      pass: passlleida 
      A: 1.1.1.1
      AA: ff80::1

Ya tenemos el **servidor dns** configurado y listo para funcionar, el siguiente paso es instalarlo como servicio de arranque automátic en el inicio del ordenador.

