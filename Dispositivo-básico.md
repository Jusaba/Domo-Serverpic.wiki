Como se describió en la [Introducción](https://github.com/Jusaba/Domo-Serverpic.wiki.git), el sistema domótico se compone de la centralita, los terminales y los dispositivos entre los que diferenciábamos entre transductores y sensores.
En este apartado se va a profundizar en los dispositivos. Tal como se indicó e esa introducción, el objetivo del proyecto es proporcionar herramientas y documentación para que cualquier persona con conocimientos básicos de electrónica y programación pueda diseñarse dispositivos a medida de sus necesidades.

Tanto los sensores como los transductores serán elementos que se conectarán a Serverpic y, unos, esperarán a recibir ordenes para convertirlas en actuaciones y otros, recogerán información del entorno y la mandarán a algún destinatario conectado a Serverpic.

Inicialmente, los dispositivos deben ser configurados, es decir, se les debe indicar a que SSID conectarse, la ubicación de Serverpic y el nombre con el que se ha de conectar, para ello, cuando el dispositivo se arranca por primera vez, crea una red wifi y conectándonos a ella con un terminal, le proporcionaremos los datos de configuración. Una vez configurado, el dispositivo guarda los parámetros en la EEPROM de forma que cuando arranque de nuevo, pueda recuperar esos datos y utilizarlos para conectarse a Serverpic. Una vez conectado a Serverpic, el dispositivo, además de aceptar ordenes y proporcionar información, debe supervisar la conexión con Serverpic y responder a las peticiones de hardware que se le puedan hacer en local ( pulsador on/off, reset, .... ).

Según la función para la que se diseñe cada dispositivo, aceptará unas ordenes y proporcionara una información que será particular de cada diseño, no es lo mismo un interruptor que uns sonda de temperatura o un detector de inundación, cada dispositivo tiene unos comportamientos particulares,  sin embargo, lo que es la configuración, la conexión, la gestión de la EEPROM...... son facilidades que van a compartir todos ellos. Para proporcionar esas facilidades se han diseñado unas librerías que se encuentran en un [repositorio](https://github.com/oscarsm91/LibreriasServerpic) y se componen de los siguientes módulos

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

Para el desarrollo de los dispositivos partiremos de una estructura básica desarrollada sobre un módulo al que se he denominado **Módulo Básico**  

En la siguiente figura se describe el diagrama de flujo de funcionamiento de un **Módulo Básico** en el que se basará cualquier dispositivo que se desee conectar a Serverpic.
 
![](https://s3.amazonaws.com/bucket.jusaba.imagenes/ModuloBasico.png)

Cuando arranca el módulo, lo primero que se hace es cargar las librerias y los ficheros de configuración, inmediatamente después, recupera el flag de configuración grabado en EPROM, si el flag es 0, entiende el módulo que no está configurado y se pone en modo AP creando una red wifi  **Jusaba** con password **24081960**, conectandose a esa red con un terminal en la dirección **192.168.4.1** se nos presenta un formulario de configuración que deberemos rellenar con los datos de la SSID, la ubicación de Serverpic y el nombre que deseamos para este dispositivo una vez se conecte a Serverpic. Con los datos rellenados, enviamos el formulario al módulo que almacenará en la Erpom para establecer la conexión, al mismo tiempo, se pne el flag de configuración a 1 para indicar al módulo en el próximo arranque que ya está configurado.

Si cuando arranca el módulo, el flag de configuración está a 1 indica que ya está configurado, entonces, se recuperan de la Eprom los datos de conexión a la SSID y se conecta, si la conexión es satisfactoria, se recuperan los datos de conexión a Serverpic y se establece esa conexion. 
Una vez conectado a Serverpic, se recuperan otros datos de configuración que indicará al módulo si tiene que interactuar con HomeKit y WebSocket y si tiene que gestionar estadisticas de arranques, perdidas de conexión y recepción de comandos.
El siguiente paso es recuperar el ultimo estado en el que se encontraba el dispositivo en la última parada y restablecerlo a ese estado. 

```C++
#include "ServerPic.h"
#include "IO.h"

void setup() {

  	#ifdef Debug																		//Usamos el puereto serie solo para debugar	
		Serial.begin(9600);																//Si no debugamos quedan libres los pines Tx, Rx para set urilizados
		Serial.println("Iniciando........");
	#endif
	EEPROM.begin(128);																	//Reservamos zona de EEPROM

  	pinMode(PinReset, INPUT_PULLUP);           											//Configuramos el pin de reset como entrada


	if ( LeeByteEprom ( FlagConfiguracion ) == 0 )										//Comprobamos si el Flag de configuracion esta a 0
	{																					// y si esta
		ModoAP();																		//Lo ponemos en modo AP

	}else{																				//Si no esta
 
		if ( ClienteSTA() )																//Lo poenmos en modo STA y nos conectamos a la SSID
		{																				//Si jha conseguido conectarse a ls SSID en modo STA
	        if ( ClienteServerPic () )													//Intentamos conectar a ServerPic
    		{
				CheckFirmware();    													//Comprobamos si el firmware esta actualizado a la ultima version
		    	#ifdef Debug
        			Serial.println(" ");
        			Serial.println("Conectado al servidor...");
      			#endif 

				DataConfig aCfg = EpromToConfiguracion ();     							//Leemos la configuracin de la EEprom
				char USUARIO[1+aCfg.Usuario.length()]; 
				(aCfg.Usuario).toCharArray(USUARIO, 1+1+aCfg.Usuario.length());         //Almacenamos en el array USUARIO el nombre de usuario 
				cDispositivo = USUARIO;
				lHomeKit = aCfg.lHomeKit;
				lWebSocket = aCfg.lWebSocket;
				lEstadisticas = aCfg.lEstadisticas;

				if ( lEstadisticas )													//Si están habilitadas las estadisticas, actualizamos el numero de inicios
				{
					GrabaVariable ("inicios", 1 + LeeVariable("inicios") );
				}

				//#endif
    		}
    	}	
	}
    cSalida = LeeValor();																//Arrancamos con el ultimo valor
    if ( cSalida == "ERROR")															//Si no habia ultimo valor, arrancamos con On
    {
    	DispositivoOn();			
    }else{																				//Si existia ultimo valor, arrancamos con el valor registrado
    	if (cSalida == "On")
    	{
    		DispositivoOn();
    	}
    	if (cSalida == "Off")
    	{
    		DispositivoOff();
    	}	
	}	
}
```
