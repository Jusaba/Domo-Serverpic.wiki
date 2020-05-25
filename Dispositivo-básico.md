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
 
![](https://s3.amazonaws.com/bucket.jusaba.imagenes/ModuloBasico.jpg)

El diagrama de flujo se ha dividido en los dos bloques típicos utilizados en Arduino: Setup() y Loop()

El el bloque setup() se configuran los terminales del módulo y se gestiona el arranque

Cuando arranca el módulo, lo primero que se hace es cargar las librerias y los ficheros de configuración, inmediatamente después, recupera el flag de configuración grabado en EPROM, si el flag es 0, entiende el módulo que no está configurado y se pone en modo AP creando una red wifi  **Jusaba** con password **24081960**. Conectandose a esa red con un terminal en la dirección **192.168.4.1** se nos presenta un formulario de configuración que deberemos rellenar con los datos de la SSID, la ubicación de Serverpic y el nombre que deseamos para este dispositivo una vez se conecte a Serverpic. Con los datos rellenados, enviamos el formulario al módulo, este los almacenará en la Erpom para establecer la conexión, al mismo tiempo, se pone el flag de configuración a 1 para indicar al módulo en el próximo arranque que ya está configurado.

Si cuando arranca el módulo, el flag de configuración está a 1 el módulo entiende que ya fué configurado, entonces, se recuperan de la Eprom los datos de conexión a la SSID y se intenta conectar, si la conexión es satisfactoria, se recuperan los datos de conexión a Serverpic y se establece esa conexión. 
Una vez conectado a Serverpic, se chequea la versión del último firmware publicado y se actualiza si es necesario, luego se recuperan otros datos de configuración que indicará al módulo si tiene que interactuar con HomeKit y WebSocket y si tiene que gestionar estadisticas de arranques, perdidas de conexión y recepción de comandos.
El siguiente paso es recuperar el ultimo estado en el que se encontraba el dispositivo en la última parada y restablecerlo a ese estado, esto es útil para cuando el dispositivo se desconecto por un fallo de red electrica ( por ejempolo ). Cuando el dispositivo se inicia por primera vez, no existe ultimo valor y recibe del servidor el texto **ERROR**. 

En el bloque loop() se supervisa el botón de reset, la conexión con el seervidor y se interactua con el.
En primer lugar, se comprueba si el botón de reset está pulsado y, en caso de que esté pulsado comprueba si es una pulsación corta que hace que el módulo se reinicie o una pulsación larga que restablece el módulo  a sus condiciones de fábrica. Si el reset no está pulsado, se comprueba si existe conexión con Serverpic y si se ha perdido la conexión hace intentos de reconexión hasta que lo consigue. Si la conexión es correcta, comprueba si se ha recibido algún mensaje de Serverpic testeadno el flag oMensaje.lRxMensaje y, si se ha recibido actuará en consecuencia, esto es interactuar con Serverpic. POr último, se refresca el WDT.


A continuación se detalla el código de ambos bloques

```C++
//----------------------------------
// Carga de Librerias
// Carga ficheros de configuración
//----------------------------------

#include "ServerPic.h"
#include "IO.h"

void setup() {

  #ifdef Debug																						 
	Serial.begin(9600);																		 
	Serial.println("Iniciando........");
  #endif
 
  //----------------------------------
  //Inicializa Eprom
  //----------------------------------
  EEPROM.begin(128);																	

  //----------------------------------
  //Pin de Reset
  //----------------------------------
  pinMode(PinReset, INPUT_PULLUP);           											

  //----------------------------------
  //Lee el Flag de configuracion
  //----------------------------------
  if ( LeeByteEprom ( FlagConfiguracion ) == 0 )											 
  {
	//-------------------------------------------		
	//Si es 0 se pone en modo AP para la configuracion
	//Se crea la red Jusaba con passwoer 24081960
	//Conectandosnos con terminal e esta red a la direccion 192.168.4.1
	//Se presenta formulario de configuracion 
	//-------------------------------------------																			 
	ModoAP();																		
  }else{
	//-------------------------------------------
	//Si es 1, ponemos el modulo en modo STA
	//Se leen datos de configuracion y se conecta a la SSID																			
	//-------------------------------------------
 	if ( ClienteSTA() )																		 
	{	
		//-------------------------------------------																			        
	 	//Si se ha conectado a la SSID
	 	//Leemos la configuracion de la conexion a
	 	//Serverpic y establecemos conexion
		//------------------------------------------
		 if ( ClienteServerPic () )													    			 
		 {
			//-------------------------------------------
			//Chequeamos si existe actualizacion firmware
			//-------------------------------------------
			CheckFirmware();    															    	 
			#ifdef Debug
        			Serial.println(" ");
        			Serial.println("Conectado al servidor...");
      			#endif 
			//-------------------------------------------
	 		//Leemos los datos de configuracion
	 		//cDispositivo, lHomekit,lWebSocket, lEstadisticas	
			//-------------------------------------------
 			DataConfig aCfg = EpromToConfiguracion ();     											 
			char USUARIO[1+aCfg.Usuario.length()]; 
			(aCfg.Usuario).toCharArray(USUARIO, 1+1+aCfg.Usuario.length()); 
			cDispositivo = USUARIO;
			lHomeKit = aCfg.lHomeKit;
			lWebSocket = aCfg.lWebSocket;
			lEstadisticas = aCfg.lEstadisticas;

			//-------------------------------------------
	 		//Si están habilitadas las estadisticas
	 		//Se actualiza el numero de reinicios	
			//-------------------------------------------
			if ( lEstadisticas )																	 
			{
					GrabaVariable ("inicios", 1 + LeeVariable("inicios") );
			}

    		}
    	}	
  }
  //---------------------------------------------------------
  //Recuperamos el ultimo estado antes de que se desconectara
  //Si no se había registrado estado, ejecuta un proceso 
  //particular
  //---------------------------------------------------------
  cSalida = LeeValor();																    
  if ( cSalida == "ERROR")															    
  {
    	//*******************************
    	//Proceso si no se almacenó último 
    	//valor en la desconexión	
    	//*******************************	
  }else{																				    	 
    	//*******************************
    	//Proceso que pone el dispositivo 
    	//en un estado en fucnión del 
    	//contenido del ultimo valor
    	//*******************************	
  }	
}
```
```C++
void loop() {

  TestBtnReset (PinReset);

  if ( TiempoTest > 0 )
  {
	if ( millis() > ( nMiliSegundosTest + TiempoTest ) )	
	{
		nMiliSegundosTest = millis();
		if ( !TestConexion() )
		{

      	  	   //**********************************************************************
		   //Aqui pondremos las acciones a ejecutar si se pierde la conexion
		   //Por ejemplo, se puede poner el dispositivo controlado en off que seria
		   //el estado deseado cuando perdemos la conexion y no lo podemos 
		   //telecontrolar
      	  	   //**********************************************************************
		}												                                                         
 	}	
  }
    	
  oMensaje = Mensaje ();								 					 
  if ( oMensaje.lRxMensaje)										
  {
     //*******************************************************************************
     //En este punto empieza el bloque de programa particular del dispositivo según la 
     //utilización
     //Se analiza el mensaje recibido y se actúa en consecuencia
     //*******************************************************************************
  }
  wdt_reset(); 													
}
```
Para la creación del software de un dispositivo será necesario el progarma **ino** con los apartados setup() y loop() descritos y, además, será necesario de crear los ficheros de cabecera **serverpic.h** e **IO.h**.
El primero de ellos, **Serverpic.h**, en el primero de sus bloques contiene la carga de las **librerias serverpic** mencionadas anteriormente, el segundo bloque contiene la declaración de variables comunes a todos los módulos ( Universales ), a continuación, en el siguiente bloque se declaran las variables particulares para el módulo en cuestión, el siguiente bloque contiene las características del dispostivo ( ESP utilizado, nombre del ino, hardware, versión de compilación ), en otro bloque se definen las características del compilador, seguidamente se declaran unos **defines** para condicionar la compilación de funciones para Debug, HomeKit y WebSocket, se estalece el tiempo de test de conexión ( cada cuanto tiempo se harán las comprobaciones de conexión a Serverpic em el bloque setup()), luego se definen unas variables para transferir parametos del módulo a las **Librerías Serverpic** y por último se desarrollan las funciones particulares para el módulo que utilizará el programa principal.

Esta sería la estructura básica del fichero **serverpic.h**
```C++
#ifndef SERVERPIC_H
  #define SERVERPIC_H
	//----------------------------------------------
	//Include
	//----------------------------------------------
	#include <ESP8266WiFi.h>
	#include <WiFiClient.h> 
	#include <ESP8266WebServer.h>
	#include <WiFiUdp.h>
	#include <ArduinoOTA.h>

	#include "Global.h"
	#include "Configuracion.h"
	#include "Eprom.h"
	#include "ModoAP.h"
	#include "ModoSTA.h"
	#include "Servidor.h"



	//----------------------------
	//Declaracion de variables UNIVERSALES
	//----------------------------
	ESP8266WebServer server(80);												 
	WiFiClient Cliente;															 
	Telegrama oMensaje;									 					 
	String cDispositivo = String(' ');											 
	String cSalida;																 
	boolean lEstado = 0;														 
	boolean lConexionPerdida = 0;											

	boolean lHomeKit;													    	 
	boolean lWebSocket ;  														 
	boolean lEstadisticas;													
 
	unsigned long nMiliSegundosTest = 0;									


	//----------------------------
	//Declaracion de variables PARTICULARES
	//----------------------------


	boolean lOnOff = 1;														//Flag que indica si el PIR está habilitado o no												
	boolean lDispositivo = 0;												//Flag que indica que se ha dado la orden al  dispositivo remoto para que actue
	boolean lPush ;														    //Flag donde para que indica si se usa Push o no ( 1/0 )

	boolean lInput1 = 0;													//Flag donde se almacenará el estado de la entrada 1
	boolean lInput2 = 0;													//Flag donde se almacenará el estado de la entrada 2
	int nTipoEntrada = 0;													//Variable donde se alamcana el tipo de arranque segun tabla de definiciones tipos de netrada	

	long nTiempoSueno = 0;													//Tiempo de sueño

	long nTempoInicio = 0;													//Instante en el que se ejecuta una de las funciones de tratamiento de mode de despertado
	
	//----------------------------
	//CARACTERISTICAS DISPOSITIVO
	//----------------------------
	#define ESP12							//Modelo de ESP8266
	#define Ino "pir"						//Nombre del programa principal
	#define VIno "1.0"						//Version del programa principal
	#define Placa "Nodemcu"				    //Placa utilizada
	#define VBuild  "13"
	//---------------------------------
	//CARACTERISTICAS DE LA COMPILACION
	//---------------------------------
	#define Compiler "Stino";				//Compilador
	#define VCore "2.5.2";					//Versión del Core Arduino

	#include "IO.h";



	//----------------------------------------------
	//DEBUG
	//----------------------------------------------
	#define Debug
	//----------------------------------------------
	//Pulsador-LED !SOLO PARA OUTLET!
	//----------------------------------------------	
	#define Led
	//----------------------------------------------
	//HOME KIT
	//----------------------------------------------
	//#define HomeKit

	//----------------------------------------------
	//Teimpo de Test de conexion
	//----------------------------------------------
	#define TiempoTest	14000												//Tiempo en milisegundos para Test de conexion a servidor


	//----------------------------------------------
	//TiEmpo de rebotes
	//----------------------------------------------
 	#define TempoRebotes 150


	//----------------------------------------------
 	//Definiciones tipo de entrada
	//----------------------------------------------
	#define TipoEntrada1				1
	#define TipoEntrada2				2
	#define TipoEntradaTemporizacion	3
	#define TipoEntradaNormal			4
	#define TipoEntradaOrden			5 	

	//-----------------------------------------------
	//Tiempos de sueño en segundos
	//-----------------------------------------------
	#define TiempoSuenoNormal			60


	//Variables donde se almacenan los datos definidos anteriormente para pasarlos a Serverpic.h
	//para mandar la información del Hardware y Software utilizados
	//En la libreria ServerPic.h estan definidos como datos externos y se utilizan en la funcion
	//Mensaje () para responder al comando generico #Info.
	//Con ese comando, el dispositivo mandara toda esta información al cliente que se lo pida
	// ESTOS DATOS NO SON PARA MODIFICAR POR USUARIO
	//----------------------------
	//Datos del programa principal
	//----------------------------
	String VMain = VIno;
	String Main = Ino; 
	String VModulo = VBuild;
	//----------------------------
	//Datos de compilación
	//----------------------------	
	String Compilador = Compiler;
	String VersionCore = VCore;

	//----------------------------
	//Datos de Hardware
	//----------------------------	
	String ModeloESP = Modelo;
	String Board = Placa;



void GrabaTiempoSueno ( int nSegundos )
{
	GrabaIntEprom ( nPosicionDataUsuario, nSegundos );
	EEPROM.commit();
}
int LeeTiempoSueno ( void )
{
	int nSegundos = LeeIntEprom ( nPosicionDataUsuario );
	return ( nSegundos );
}
void GrabalPuh ( boolean lFlagPush )
{
Serial.print("Graba lPush: ");
Serial.println (lPush);	
	if ( lPush )
	{
		GrabaIntEprom ( nPosicionDataUsuario + 1, 1 );
	}else{
		GrabaIntEprom ( nPosicionDataUsuario + 1, 0 );
	}
	EEPROM.commit();

}
boolean LeelPush ( void )
{
	boolean lSalida;
	int nPush = LeeIntEprom ( nPosicionDataUsuario + 1 );
	if ( nPush == 1)
	{
		lSalida = 1;
	}else{
		lSalida = 0;
	}
	return lSalida;
}
/**
******************************************************
* @brief Enciende el led
*
*/
void EnciendeLed (void)
{
  digitalWrite(PinLed, LOW);	
}
/**
******************************************************
* @brief Apaga el led
*
*/
void ApagaLed (void)
{
  digitalWrite(PinLed, HIGH);	
}
/**
******************************************************
* @brief Devielve el estado del dispositivo
*
* @return devuelve <b>1</b> si el dispositivo esta conectado o <b>0<\b> en caso de que no este conectado
*/
boolean GetDispositivo (void)
{

	return ( lOnOff );

}
/**
******************************************************
* @brief Pone el dispositivo en On
*
*/
void DispositivoOn (void)
{
	lOnOff=1;
}
/**
******************************************************
* @brief Pone el dispositivo en OPff
*
*/
void DispositivoOff (void)
{
 	lOnOff=0;
}
/**
******************************************************
* @brief Hace un flash en el led
*
*/
void FlashLed (void)
{
  EnciendeLed();
  delay(50);
  ApagaLed();
  delay(50);
  EnciendeLed();
  delay(50);
  ApagaLed();
  delay(50);
  EnciendeLed();
  delay(50);
  ApagaLed();
}
/**
******************************************************
* @brief  Manda un Push a la cuanta de Julian
*/

boolean PushJulilan (void)
{
	Serial.print("Envio Push:");
	Serial.println(lPush);
	long nMiliSegundos = 0;
	boolean lSalida = 0;
	Cliente.print("push-:-a1q5w28e6t1yoa39en7kz73afh5txd-:-utjnmdhooubzbsozeu7vkqzjkg4j4n-:-Iphone_Julian-:-Deteccion Movimiento-:-Se ha detectado movimiento-:-updown");
	Cliente.print("\n");
	delay(200) ;					
   	nMiliSegundos = millis();
   	while ( !Cliente.available() && millis() < nMiliSegundos + 5000 ){}                         //Mientras recibamos datos del servidor
  	if ( Cliente.readStringUntil('\n') == Ok )                                                                         //Si se recibe, se ha realizado la conexion con exito
  	{
  		lSalida=1;
  	}  
  	return ( lSalida );
}
/**
******************************************************
* @brief  Manda un Push a la cuanta de Jesus
*
*/
boolean PushJesus (void)
{
	long nMiliSegundos = 0;
	boolean lSalida = 0;
	Cliente.print("push-:-ag8i5hnczdm9incg8b42zm4xpt2n7n-:-uc4niuf2dj3v82eakpduxfvkkxymtr-:-jesus-:-Deteccion Movimiento-:-Se ha detectado movimiento-:-updown");
	Cliente.print("\n");
	delay(200) ;					
   	nMiliSegundos = millis();
   	while ( !Cliente.available() && millis() < nMiliSegundos + 5000 ){}                         //Mientras recibamos datos del servidor
  	if ( Cliente.readStringUntil('\n') == Ok )                                                                         //Si se recibe, se ha realizado la conexion con exito
  	{
  		lSalida=1;
  	}  
  	return ( lSalida );
}
/**
******************************************************
* @brief  Función que se ejecuta cuando se detecta movimiento
*
*/

void PirOn (void)
{

    oMensaje.Destinatario = cDispositivo + String("#");
    oMensaje.Mensaje = "On";
    EnviaMensaje(oMensaje);
    delay(200); 			

// 	 PushJulilan();
//  PushJesus();
}
/**
******************************************************
* @brief  Función que se ejecuta ha transcurrido un tiempo desde que se detecto presencia
*
* Serviria para desconectar  o conectar algo
*
*/
void PirOff (void)
{

    oMensaje.Destinatario = cDispositivo + String("#");
	oMensaje.Mensaje = "Off";
	EnviaMensaje(oMensaje);
	delay(200);
}
/**
******************************************************
* @brief Habilita las entradas
*
*/
void  InputsEnable (void)
{
	digitalWrite(Enable_1, LOW);
	digitalWrite(Enable_2, LOW);	
}
/**
******************************************************
* @brief Deshabilita las entradas
*
*/
void  InputsDisable (void)
{
	digitalWrite(Enable_1, HIGH);
	digitalWrite(Enable_2, HIGH);	
}
/**
* @brief Pone a dormir el módulo
*
*/
void Dormir (void)
{
	InputsEnable();														//Hbilitamos las entradas
	Cliente.print("exit");                                              //Pedimos al servidor que cierre el socket
	Cliente.print("\n");                                                                  
	delay(2000);														//Damos tiempo a que se envia la petición
	ESP.deepSleep (nTiempoSueno*1e6, WAKE_RF_DEFAULT);					//Ponemos el micro a dormir
}
/**
* @brief Pone en modo normal al modulo
*
*/
void Despertar (void)
{
	nTipoEntrada = TipoEntradaOrden;
}
#endif
```
