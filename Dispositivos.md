Como se describió en la [Introducción](https://github.com/Jusaba/Domo-Serverpic.wiki.git), el sistema domótico se compone de la centralita, los terminales y los dispositivos entre los que diferenciábamos entre transductores y sensores.
Ya tenemos Serverpic funcionando, ya es posible conectarnos a el abriendo un socket con un terminal y ya es posible que cualquier dispositivo capaz de abrir un socket también se pueda conectar. En este apartado le toca el turno a los dispositivos.

Tal como se indicó e esa introducción, el objetivo del proyecto es proporcionar herramientas y documentación para que cualquier persona con conocimientos básicos de electrónica y programación pueda diseñarse dispositivos a medida de sus necesidades.

Tanto los sensores como los transductores serán elementos que se conectarán a Serverpic y, unos, esperarán a recibir ordenes para convertirlas en actuaciones y otros, recogerán información del entorno y la mandarán a algún destinatario conectado a Serverpic.

Inicialmente, los dispositivos deben ser configurados, es decir, se les debe indicar a que SSID conectarse, la ubicación de Serverpic y el nombre con el que se ha de conectar, para ello, cuando el dispositivo se arranca por primera vez, crea una red wifi y conectándonos a ella con un terminal, le proporcionaremos los datos de configuración. Una vez configurado, el dispositivo guarda los parámetros en la EEPROM de forma que cuando arranque de nuevo, pueda recuperar esos datos y utilizarlos para conectarse a Serverpic. Una vez conectado a Serverpic, el dispositivo, además de aceptar ordenes y proporcionar información, debe supervisar la conexión con Serverpic y responder a las peticiones de hardware que se le puedan hacer en local ( pulsador on/off, reset, .... ).

Según la función para la que se diseñe cada dispositivo, aceptará unas ordenes y proporcionara una información que será particular de cada diseño, no es lo mismo un interruptor que una sonda de temperatura o un detector de inundación, cada dispositivo tiene unos comportamientos particulares,  sin embargo, lo que es la configuración, la conexión, la gestión de la EEPROM, el análisis de los mensajes, ...... son facilidades que van a compartir todos ellos. Para proporcionar esas facilidades se han diseñado unas librerías que se encuentran en este [repositorio](https://github.com/oscarsm91/LibreriasServerpic) y se componen de los siguientes módulos

```
Configuracion 	Funciones para configurar el módulo. Crea una estructura de datos de configura-
                ción ( DataConfig ) y las funciones para almacenarla y recuperarla de la EPROM.
Eprom 		Funciones para operar con la EEPROM. Permiten guardar/recuperar configuraciones 
                del módulo en/de la EEPROM   
Global 		Funciones y parámetros generales de la aplicación que por definición no pueden 
                ser ubicadas en módulos de software específicos. 	
ModoAP 		Funciones que ponen el módulo en modo AP, envía la página de configuración, 
                una ver rellenada, la recibe y extrae los datos de configuración para 
                grabarla en Eprom con los paquetes anteriores.
ModoOTA 	Funciones que ponen el módulo en modo OTA para grabación del modulo de forma 
                inalambrica local o remota.
ModoSTA 	Funciones que ponen el módulo en modo STA y lo conecta a la red correspondiente 
                a la configuración guardada en EEPROM
Servidor 	Funciones que conectan el módulo a ServerPic y gestiona la comunicación 
                desde y hacia  ServerPic mediante una estructura de datos definida en este 
                modulo ( Telegrama )	
```
Como se decía, estas librerías contienen las funciones comunes a todos los dispositivos, cualquier dispositivo hará uso de estas librerías para desarrollar la función para la que fue diseñado.

Para el desarrollo de los dispositivos partiremos de una estructura básica desarrollada sobre un módulo al que se he denominado  [Dispositivo Básico](https://github.com/Jusaba/Domo-Serverpic/wiki/Dispositivo-b%C3%A1sico) 