# Introducción 📖

El dispositivo SonOff básico es un interruptor wifi comercial muy popular a un precio muy asequible que funciona con una aplicación propia del fabricante.
Afortunadamente, el dispositivo funciona en torno a un ESP8266 y es relativamente sencillo cambiar el firmware y adaptarlo para que funcione en Serverpic.
En la siguiente imagen se puede observar el dispositivo
 
![](https://s3.amazonaws.com/bucket.jusaba.imagenes/SOnOffBasico.jpg)

Lo primero que debemos hacer es abrirlo y acceder a los pines para su programación según la siguiente imagen

![](https://s3.amazonaws.com/bucket.jusaba.imagenes/Sonoff_PINOUT.jpg)

En esta imagen también se observa los pines asignados al relé al led y al pulsador, información indispensable crear el firmware para Serverpic.

El firmware que vamos a utilizar es exactamente igual al [Alimentador USB](https://github.com/Jusaba/Domo-Serverpic/wiki/Alimentador-USB), tan solo deberemos cambiar los pines utilizados y la lógica para activar/desactivar el relé por lo que no se va a repetir la parte código.