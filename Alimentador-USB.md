# Introducción 📖
Se va a describir en este apartado uno de los módulos más sencillos que nos ayudará a consolidar lo expuesto en el apartado de [Dispositivos](https://github.com/Jusaba/Domo-Serverpic/wiki/Alimentador-USB)

Este dispositivo se trata de un conmutador controlado desde Serverpcic que intercalado entre un alimentador USB convencional ( con conector tipo A ) y su carga, permite la conexión/desconexión de la misma desde el entorno Serverpic, un ejemplo, podría ser una cámara que se alimente con un alimentados USB, podríamos apagarla y encenderla desde Serverpic.  

El código y el hardware de este dispositivo se puede descargar desde en este [repositorio](https://github.com/oscarsm91/AlimentadorUSB), se ha incluido también el fichero que contiene el diseño 3D de la caja que se ha empleado

## Hardware 🔧

En el siguiente gráfico se puede ver el esqema del circuito, se ha excluido el tema de alimentación y conectores, el hardware real está incluido en el [repositorio](https://github.com/oscarsm91/AlimentadorUSB).

![Hardware](https://s3.amazonaws.com/bucket.jusaba.imagenes/Alimentador_USB.JPG)

El circuito no tienen ningún secreto, se ha seleccioneado el módelo ESP-01 de la familia ESP8266 por que es el más sencillo y dispone de suficientes Pin`s de Entrada/salida, para este circuito tan solo se utiliza el pin GPIO2 como salida ( IO1 en el esquema ), ese pin controla un MOSFET como conmutador de carga. Como que GPIO2 en el arranque se pone por defecto a 1, para que no se conecte la carga del MOSFET será necesario invertir la loógica de control del MOSFET y para ello, intercalamos el transistor bipolar entre ESP-01 y MOSFET, ahora, deberemos tener en cuenta que para controlar la carga utilizaremos lógica negativa.

Cuando en el pin GPIO2 haya un uno, la carga conectada al dispositivo USB estará alimentada y por el contrario, cuando en GPIO2 haya un 0, la carga se desconectará

## Comandos 🛠️

Por utilizar las librerías de Serverpcic el módulo tiene habilitadas todas las ordenes de servicio y, además, tiene las siguientes ordenes específicas de dispositivo


| Comando   | Descripcion                                                  |
| --------- | ------------------------------------------------------------ |
| On        | Conecta el dispositivo                                       |
| Off       | Desconecta el dispositivo                                    |
| Change    | Provoca un cambio de estado en el dispositivo                |
| ChangeGet | Provoca un cambio de estado en el dispositivo y manda mensaje a remitente con el nuevo estado  |
| Get       | Manda mensaje a remitente con el estado actual del dispositivo  |

## Software 💾

Para elaborar el software de este módulo, tal como hemos repitido en muchas ocasiones, partimos de la estructura del [Módulo Básico](https://github.com/Jusaba/Domo-Serverpic/wiki/Dispositivo-b%C3%A1sico), tan solo debermos incorporar el GPIO2 como pin de control, diseñar las fucniones de On y Off y diseñar el bloque **Interactua con Serverpic**

A continuación se detallan los distintos bloques de código

**IO.h**
Este fichero establece los pin a utilizar, auqneu puede utilizar otros modelos de ESP, en el diseño hemos utilizado el ESP01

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