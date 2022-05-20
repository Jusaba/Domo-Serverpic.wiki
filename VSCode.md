El editor de texto dle IDE de la plataforma Arduino, aunque cumple su cometido, resulta ser bastante límitado para un programador por lo que es necesario recurrir a herramientas más adecuadas.

Entre varias posibilidades se ha optado por VSCode que es un editor de texto Open Source desarrollado por Microsoft que destaca por ser ligero, extensible y personalizable y que está cogiendo una gran popularidad.

Lo primero que debemos hacer es descargar el paquete desde el  [sitio oficial](https://code.visualstudio.com/download)

Una vez descargado, lo instalamos de la forma habitual

Ya tenemos el editor instalado, ahora es necesario adaptarlo a C++ y Arduino para poder utilizarlo para programar nuestros 'cacharros'. Cargaremos las extensiones

            - C/C++ Extension Pack. Este pack incluye varias extensiones que si bien no son necesarias nos pueden ir muy bien. Este pack incluye las siguientes exensiones:
            
                C/C++ 
                C/C++ Themes
                CMake
                CMAke Tools
                Doxygen Documentation Generator
                Better C++ Syntax 
                Remote Development Extension Pack

            - Arduino    

Para compilar utilizaremos Arduino-cli, para ello, lo descargamos del sitio oficial, lo dejamos en c:\Arduino-cli y cargamos el paquete ESP8266 2.7.4 ( Version utilizada en el momento de elaborar este documento ) usado habitualmente y comprobado su correcto funcionamiento. 

El siguiente paso es configurar la extensión Arduino para que utilice Arduino-cli como compilador según esta configuracion

![](Imagenes/VSCode/ConfiguracionArduino_2.jpg)
![](Imagenes/VSCode/ConfiguracionArduino_3.jpg)
![](Imagenes/VSCode/ConfiguracionArduino_4.jpg)

![](Imagenes/VSCode/ConfiguracionArduino_2.JPG)

Y listo, preparado para utilizar VSCode como IDE para nuestros proyectos