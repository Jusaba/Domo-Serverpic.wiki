# Introducción 📖
El dispositivo SonOffS20 es otro dispositivo que se puede conectar a Serverpic y que tiene como objetivo poder conectar/desconectar cargas conectadas a la red eléctrica.

Es otro de los dispositivos de la familia Outlet y el código está almacenado en el [repositorio](https://github.com/oscarsm91/Outlet)

Este módulo es un módulo comercial aunque, en el catalogo del fabricante ya no aparece como dispositivo comercializado, existen nuevas versiones que todavía no hemos tenido ocasión de analizar.

En la siguiente imagen se puede ver el dispositivo

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/SonOffS20_dispositivo.jpg)


## Hardware 🔧

Por ser un producto comercial, para conocer el hardware es aconsejable acceder a los datos del fabricante no obstante, se puede ver el esquema en este [pdf](https://github.com/oscarsm91/Outlet/blob/master/Hard/SonOffS20/S20_EU.SCH.pdf) almacenado en el repositorio

Los detalles del hardware que más nos interesan son:

```
El boton On/Off está conectado a GPIO 0
El relé esta conectado a GPIO 12
El led está conectadpo a GPIO 13
```

## Comandos 🛠️

Por utilizar las librerías de Serverpcic el módulo tiene habilitadas todas las [ordenes de servicio](https://github.com/oscarsm91/Outlet/wiki#comandos-gen%C3%A9ricos-%EF%B8%8F) y, además, tiene las siguientes ordenes específicas de dispositivo


| Comando   | Descripcion                                                  |
| --------- | ------------------------------------------------------------ |
| On        | Conecta el dispositivo                                       |
| Off       | Desconecta el dispositivo                                    |
| Change    | Provoca un cambio de estado en el dispositivo                |
| ChangeGet | Provoca un cambio de estado en el dispositivo y manda mensaje a remitente con el nuevo estado  |
| Get       | Manda mensaje a remitente con el estado actual del dispositivo  |

## Software 💾

Para elaborar el software de este módulo, como siempre, partimos de la estructura del [Módulo Básico](https://github.com/Jusaba/Domo-Serverpic/wiki/Dispositivo-b%C3%A1sico), 

En **IO.h** se definen los pines de trabajo

```C++
	#ifdef SONOFF_S20
		int PinReset = 0;	//Pin empleado para pulsador reset
		int PinSalida = 12;	//Pin salida para control dispositivo
		int PinPulsador = 0;	//Pulsador
		int PinLed = 13;
	#endif	
```

tan solo debermos incorporar el GPIO2 como pin de control, diseñar las fucniones de On y Off y diseñar el bloque **Interactua con Serverpic**

A continuación se detallan los distintos bloques de código.
Se hace una exposición  detallada del software, se incluyen comentarios para complementar la explicación de la entrada anterior, en los próximos módulos, la descripción no será tan extensa, se expondrá unicamente las particularidades del dispositivo.

**IO.h**

```C++
#ifndef IO_H
	#define IO_H


	#ifdef ESP01
		#define Modelo "ESP01"
		int PinReset = 0;														
		int PinSalida = 2;
	#endif
	#ifdef ESP11
		#define Modelo "ESP11"
		int PinReset = 0;														
		int PinSalida = 2;
	#endif		
	#ifdef ESP12
		#define Modelo "ESP12"
		int PinReset = 0;														
		int PinSalida = 12;		
	#endif	

#endif
```
Este fichero establece los pin a utilizar, aunque puede utilizar otros modelos de ESP, en el diseño hemos utilizado el ESP01 y, como se puede ver, como pin de salida utilizadmos GPIO2

**Serverpic.h**

```C++
#ifndef SERVERPIC_H
	#define SERVERPIC_H

	//----------------------------------------------
	//Includes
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

	String cSalida;															
	String cDispositivo = String(' ');	
	boolean lEstado = 0;													
	boolean lConexionPerdida = 0;											

	boolean lHomeKit;													    
	boolean lWebSocket ;  													
	boolean lEstadisticas;													
 
	long nMiliSegundosTest = 0;																					 

	//----------------------------
	//Declaracion de variables PARTICULARES
	//----------------------------


	//----------------------------
	//CARACTERISTICAS DISPOSITIVO
	//----------------------------
	#define ESP01							
	#define Ino "AlimentadorUSB" 			
	#define VIno "1.1"						
	#define Placa "ESP-01 POWER USB 1.0"	
	#define VBuild  "6"	
					
	//---------------------------------
	//CARACTERISTICAS DE LA COMPILACION
	//---------------------------------
	#define Compiler "Stino";				//Compilador
	#define VCore "2.5.2";					//Versión del Core Arduino

	#include "IO.h";



	//----------------------------------------------
	//DEBUG
	//----------------------------------------------
	//#define Debug
	//----------------------------------------------
	//HOME KIT
	//----------------------------------------------
	#define HomeKit
	//----------------------------------------------
	//Web Socket
	//----------------------------------------------
	#define WebSocket	

	//----------------------------------------------
	//Teimpo de Test de conexion
	//----------------------------------------------
	#define TiempoTest	14000												


	//--------------------------------------------------------------------------
	//Variables donde se almacenan los datos definidos anteriormente para 
	//pasarlos a Serverpic.h para mandar la información del Hardware 
	//y Software utilizados. 
	//En la libreria ServerPic.h estan definidos como datos externos y se 
	//utilizan en la funcion Mensaje () para responder al comando generico #Info.
	//Con ese comando, el dispositivo mandara toda esta información al cliente 
	//que se lo pida
	//ESTOS DATOS NO SON PARA MODIFICAR POR USUARIO
	//--------------------------------------------------------------------------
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

	//----------------------------
	//Funciones particulares
	//----------------------------	

	/**
	******************************************************
	* @brief Devuelve el estado en el que se encuentra el dispositivo
	*
	* @param Devuelve 1 si el dispositivo esta en On, 0 en caso contrario
	*/
	boolean GetDispositivo (void)
	{
		boolean lEstadoDispositivo;
		if ( digitalRead(PinSalida) == 0 )
		{
			lEstadoDispositivo = 1;
		}else{
			lEstadoDispositivo = 0;
		}
		return ( lEstadoDispositivo );
	}
	/**
	******************************************************
	* @brief Pone el dispositivo en On
	*
	*/
	void DispositivoOn (void)
	{
		digitalWrite(PinSalida, LOW);
	}
	/**
	******************************************************
	* @brief Pone el dispositivo en OPff
	*
	*/
	void DispositivoOff (void)
	{
 		digitalWrite(PinSalida, HIGH);
	}


#endif
````
Este fichero es muy similar al expuesto en el [Módulo Básico](https://github.com/Jusaba/Domo-Serverpic/wiki/Dispositivo-b%C3%A1sico).

No utiliza VARIABLES PARTICULARES, Las características del dispositivo  son las propias de este dispositivo y por últinmo las funciones particulares, utiliza tres funciones muy sencillas, DispositivoOn, DispositivoOff y GetDispositivo que por su sencillez no se van a comentar, tan solo, observar el empleo de lógica negativa para encender/apagar la carga.

**AlimentadorUSB.ino**

El programa principal, a diferencia del [Módulo Básico](https://github.com/Jusaba/Domo-Serverpic/wiki/Dispositivo-b%C3%A1sico) desarrolla los bloques encargados del análisis de mensaje recibido para la conexión/desconexión de la carga, empezamos por el bloque **setup()**

```C++


void setup() {

  #ifdef Debug																 
	Serial.begin(9600);												 
	Serial.println("Iniciando........");
  #endif
  EEPROM.begin(128);														
  pinMode(PinReset, INPUT_PULLUP);                       
  pinMode(PinSalida, OUTPUT);       //Configuramos el pin del transistor como salida salida
  DispositivoOff ();	            //Apagamos el dispositivo cuando arranca

  if ( LeeByteEprom ( FlagConfiguracion ) == 0 )
  {																			 
	ModoAP();														
  }else{																 
	if ( ClienteSTA() )
	{																	        
		if ( ClienteServerPic () )				   					    		 
		{
			CheckFirmware();    											    	 
			#ifdef Debug
        			Serial.println(" ");
        			Serial.println("Conectado al servidor");
      			#endif 
			DataConfig aCfg = EpromToConfiguracion (); 
			char USUARIO[1+aCfg.Usuario.length()]; 
			(aCfg.Usuario).toCharArray(USUARIO, 1+1+aCfg.Usuario.length()); 
			cDispositivo = USUARIO;
			lHomeKit = aCfg.lHomeKit;
			lWebSocket = aCfg.lWebSocket;
			lEstadisticas = aCfg.lEstadisticas;
			if ( lEstadisticas )
			{
				delay(200);				
				GrabaVariable ("inicios",1 + LeeVariable("inicios") );
				delay(200);
			}
    			cSalida = LeeValor();													
      			if ( cSalida == "ERROR")        //Si no tiene registrado ultimo valor												      			 
      			{                               //por que es nuevo o por cualquier
      				DispositivoOn();        //otra causa, conectamos la carga
      			}else{				//Si si que se registro ultimo valor 													      				      				 
      				if (cSalida == "On")    //ponemos la carga tal como quedó
      				{                       //cuando se desconecto el dispositivo
      					DispositivoOn();
      				}
      				if (cSalida == "Off")
      				{
      					DispositivoOff();
      				}	

      			}	
    		}
    	}	
	}
}
```
Se han comentado los bloques que se han añadido respecto al [Módulo Básico](https://github.com/Jusaba/Domo-Serverpic/wiki/Dispositivo-b%C3%A1sico)

**loop()**

```C++
void loop() {

  /*----------------
  Comprobacion Reset
  ------------------*/
  TestBtnReset (PinReset);

  /*----------------
  Comprobacion Conexion
  ------------------*/
  if ( TiempoTest > 0 )
  {
      if ( millis() > ( nMiliSegundosTest + TiempoTest ) )  //Comprobamos si existe conexion  
      {
          nMiliSegundosTest = millis();
          if ( !TestConexion(lEstadisticas) )		  //Si se ha perdido la conexion
          {
              lConexionPerdida = 1;			  //Flag de perdida conexion a 1
	      if ( GetDispositivo() )			  //Si el dispositivo estaba a On
	      {
	          lEstado = 1;				  //Guardamos ese estado para 
                                                          //recuperarlo en la reconexion
	          DispositivoOff();			  //Ponemos a Off el dispositivo	
	      }	
           }else{																			 
	          if ( lConexionPerdida )             	  //Comprobamos si una reconexion 
                                                          //( por perdida anterior )
	          {					  //Si lo es
		       lConexionPerdida = 0;              //Reseteamos flag de reconexion
		       digitalWrite(PinSalida, !lEstado); //Ponemos el dispositivo en el 
                                                          //estado anterior a la perdida  
                                                          //de conexion
		       lEstado = 0;    			  //Reseteamos el Flag lEstado
	           }	
            }	
       }	
  }

  /*----------------
  Analisis comandos
  ------------------*/
  oMensaje = Mensaje ();								 					 
  if ( oMensaje.lRxMensaje)			//Si se ha recibido ( oMensaje.lRsMensaje = 1)
  {
      #ifdef Debug				
	 Serial.println(oMensaje.Remitente);						
	 Serial.println(oMensaje.Mensaje);
      #endif	

      //En este punto empieza el bloque de programa particular del dispositivo					

       if (oMensaje.Mensaje == "On")		//Si se recibe "On", se pone PinSalida a '1'
       {	
            DispositivoOn();	
	    cSalida = "On";                     //Preparamos el mensaje para enviar a HomeKit
                                                //Y/o WebSocket 
       }
       if (oMensaje.Mensaje == "Off")		//Si se recibe "Off", se pone PinSalida a '0'
       {	
	    DispositivoOff();	
	    cSalida = "Off";                    //Preparamos el mensaje para enviar a HomeKit
                                                //Y/o WebSocket  
       }
       if (oMensaje.Mensaje == "Change")	//Si se recibe 'Change',  
       {	                                //cambia el estado de PinSalida
            if ( GetDispositivo() )             //Para ello, miramos el estado
	    {                                   //actual
	        DispositivoOff();               //y lo cambiamos
		cSalida = "Off";                //Preparamos cSalida para  
	    }else{                              //para informar a HomeKit                  
		DispositivoOn();                //y/o WebSocket
		cSalida = "On";
	    }
       }
       if (oMensaje.Mensaje == "ChangeGet")	//Si se recibe 'ChangeGet', cambia 
                                                //el estado de PinSalida y devuelve 
                                                //el nuevo estado al remitente 
       {	
            if ( GetDispositivo() )
	    {
	        DispositivoOff();
		cSalida = "Off";
	    }else{
		DispositivoOn();
		cSalida = "On";					
	    }
	    oMensaje.Mensaje = cSalida;	       //Confeccionamos el mensaje para el servidor 
 	    oMensaje.Destinatario = oMensaje.Remitente;
	    EnviaMensaje(oMensaje);           //Y lo enviamos
	}			
	if (oMensaje.Mensaje == "Get")        //Si se recibe 'Get', 
	{                                     //se devuelve el estado de PinSalida al remitente	
	    if ( GetDispositivo() )
	    {
	        cSalida = "On";
	    }else{
		cSalida = "Off";
	    }
	    oMensaje.Mensaje = cSalida;       //Confeccionamos el mensaje a para el servidor 
	    oMensaje.Destinatario = oMensaje.Remitente;
	    EnviaMensaje(oMensaje);	
	    cSalida = String(' ');	      //No ha habido cambio de estado, 
                                              //Vaciamos cSalida para que no se envie 
                                              //a WebSocket y a HomeKit 
	}	

	//--------------------------------------------------------------------
 	//                    Actualizacion ultimo valor
 	//--------------------------------------------------------------------
        //Si hay cambio de estado, se lo indicamos al servidor para actualizar
        //ultimo valor, daro que se usara para restablecer el dispositivo
        //tras una desconexion no deseada ( fallo red electrica )
	if ( cSalida != String(' ') )	      
	{	                              
	    EnviaValor (cSalida);	      
	}
	//--------------------------------------------------------------------
 	//                    Actualizacion WebSocket
 	//--------------------------------------------------------------------
        //Si hay cambio de estado y está habilitado WebSocket se envia el 
        //nuevo estado a WebSocket
	#ifdef WebSocket
	    if ( cSalida != String(' ') && lWebSocket )	
	    {	
	         EnviaMensajeWebSocket(cSalida);
	    }
	#endif

	//--------------------------------------------------------------------
 	//                    Actualizacion HomeKit
 	//--------------------------------------------------------------------
        //Si hay cambio de estado y está habilitado HomeKit se envia el 
        //nuevo estado a HpmeKit
	#ifdef HomeKit
	    if ( cSalida != String(' ') && oMensaje.Remitente != ( cDispositivo + String("_") ) && lHomeKit ) 
	    {
		oMensaje.Destinatario = cDispositivo + String("_");
		oMensaje.Mensaje = cSalida;
		EnviaMensaje(oMensaje);
	    }
	#endif		

	cSalida = String(' ');                   //Limpiamos cSalida para iniciar
                                                 //un nuevo analisis

	if ( lEstadisticas )	                 //Si están habilitadas estadísticas
	{                                        //Actualizamos numero comandos ejecutados
	    GrabaVariable ("comandos", 1 + LeeVariable("comandos") );
	}	


	nMiliSegundosTest = millis();		//Refrescamos nMiliSegundosTest para no 
                                                //hacer test de conexión por que si se 
                                                //ha recibido mensaje es que hay conexion	
	
	
  }
  wdt_reset(); 					//Refrescamos WDT

}
```
## Compilación ⚙️
Para compilar, se debe compilar Outlet.ino  como de costumbre, en nuestro caso se ha utilizado Stino pero puede utilizarse el IDE de arduino.
Para poder cambiarle el firmware es necesario abrir el dispositivo y acceder a los Pins de grabación

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/SonOffS20_pines.jpg)

Las parametros para la compilación son los siguientes

```
Placa: 				Generic ESP8266 Module
CPU Frecuency:			80 MHZ
CRYSTAL Frecuency:		26 MHZ
Debug Level:			none
Debug Port:			Disabled
Esase Flash:			Only sketch
Expressid FW:			nonos-sdk 2.2.1 (legacy)
Exceptiosn:			Disabled	
Flash Frecuency:		40 MHZ
Flash Mode:			DOUT ( compatible )
Flash Size:			1M(no SPIFFS)
IwIP Variant:			v2 Lower Memory
Reset Method:    	        ck
SSL SUport:            		ALL SSL chiphers (most compatible)
Upload Speed:			115200
VTables:			Flash

```
Una vez compilado y cargado, la primera vez que se enciende, se crea la red Wifi Jusaba con password 24081960, nos conectamos a esa red y accedemos a la pagina de configuración 192.168.4.1, rellenamos los datos de configuración y enviamos el formulario, desconectamos y conectamos el dispositivo y si todo se ha realizado correctamente el dispositivo se conectará a Serverpic.

Lo primero que hará será chaquear si hay una versión de firmware publicada distinta a la que se le ha grabado y si es así, el dispositivo cargará la nueva versión.

  