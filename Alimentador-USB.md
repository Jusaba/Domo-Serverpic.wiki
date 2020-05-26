# Introducción 📖
Se va a describir en este apartado uno de los módulos más sencillos que nos ayudará a consolidar lo expuesto en el apartado de [Dispositivos](https://github.com/Jusaba/Domo-Serverpic/wiki/Alimentador-USB)

El código y el hardware de este dispositivo se puede descargar desde en este [repositorio](https://github.com/oscarsm91/AlimentadorUSB)

## Hardware 🔧

En el siguiente gráfico se puede ver el esqema del circuito, se ha excluido el tema de alimentación y conectores, el hardware real está incluido en el [repositorio](https://github.com/oscarsm91/AlimentadorUSB).

![Hardware](https://s3.amazonaws.com/bucket.jusaba.imagenes/Alimentador_USB.JPG)

El circuito no tienen ningún secreto, se ha seleccioneado el módelo ESP-01 de la familia ESP8266 por que dispone de suficientes Pin`s de Entrada/salida, para este circuito tan solo se utiliza el pin GPIO2 ( IO1 en el esquema ) como salida, ese pin controla un transistor un MOSFET. El conjunto transistor-MOSFET hace las veces de un interruptor controlado con lógica negativa ( para eso se intercala el transistor bipolar )