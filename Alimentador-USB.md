# Introducción 📖
Se va a describir en este apartado uno de los módulos más sencillos que nos ayudará a consolidar lo expuesto en el apartado de [Dispositivos](https://github.com/Jusaba/Domo-Serverpic/wiki/Alimentador-USB)

El código y el hardware de este dispositivo se puede descargar desde en este [repositorio](https://github.com/oscarsm91/AlimentadorUSB)

## Hardware 🔧

En el siguiente gráfico se puede ver el esqema del circuito, se ha excluido el tema de alimentación y conectores, el hardware real está incluido en el [repositorio](https://github.com/oscarsm91/AlimentadorUSB).

![Hardware](https://s3.amazonaws.com/bucket.jusaba.imagenes/Alimentador_USB.JPG)

El circuito no tienen ningún secreto, se ha seleccioneado el módelo ESP-01 de la familia ESP8266 por que es el más sencillo y dispone de suficientes Pin`s de Entrada/salida, para este circuito tan solo se utiliza el pin GPIO2 como salida ( IO1 en el esquema ), ese pin controla un MOSFET como conmutador de carga. Como que GPIO2 en el arranque se pone por defecto a 1, para que no se conecte la carga del MOSFET será necesario invertir la loógica de control del MOSFET y para ello, intercalamos el transistor bipolar entre ESP-01 y MOSFET, ahora, deberemos tener en cuenta que para controlar la carga utilizaremos lógica negativa.

## Comandos 🛠️

Por utilizar las librerías de Serverpcic el módulo tiene habilitadas todas las ordenes de servicio y, además, tiene las siguientes ordenes específicas de dispositivo


| Comando   | Descripcion                                                  |
| --------- | ------------------------------------------------------------ |
| On        | Conecta el dispositivo                                       |
| Off       | Desconecta el dispositivo                                    |
| Change    | Provoca un cambio de estado en el dispositivo                |
| ChangeGet | Provoca un cambio de estado en el dispositivo y manda mensaje a remitente con el nuevo estado  |
| Get       | Manda mensaje a remitente con el estado actual del dispositivo  |
