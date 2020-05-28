La prinmera vez que se instaló Serverpic para controlar una isntalación domótica se hizo en una Raspberry. 
Era practicamante mi primer contacto con Raspberry y con Linux, tuve que empezar de 0, instalación de sistema operativo, gestión de las IP's estáticas, gestión Wifi, instalación Apache, mysql.... y una cantidad de paquetes que si bien muchos de ellos no tenían relación directa con Serverpic, las instale´por que me ayudaban a administrar la raspberry o simplemente por que me parecieron interesantes. 
En este apartado se detalla todo lo que hice para poner en marcha **Serverpic V0** en la Raspberry que si, bien esta ya algo desfasado, puede servir como blok de notas sobre puesta en marcha de Raspberry para la gente que, como yo, tenga el Linux 'cogido con pinzas'

Los pasos de instalación van a seguir el siguiente indice

* 1. [Puesta en marcha](#id1)
    * 1.1. [Instalación del sistema operativo. Puesta en marcha](#id2)
        * 1.1.1. [Descarga del sistema operativo](#id3)
        * 1.1.2. [Grabar el Sistema operativo en SD](#id4)
    * 1.2. [Configuraciones básicas](#id5)
  	    * 1.2.1. [Cambio password](#id6)
        * 1.2.2. [Modificar puerto SSH](#id7)
        * 1.2.3. [Configuración WIFI](#id8)
            * 1.2.3.1. [WIFI en raspberry pi](#id9)	
            * 1.2.3.2. [WIFI en raspberry pi zero](#id10)
   	    * 1.2.4. [Asignación IP estática](#id11)
   	    * 1.2.5. [Actualizar repositorios](#id12)
* 2. [Software Básico](#id13)
    * 2.1. [Instalación de software genérico](#id14)
        * 2.1.1. [Screen](#id15)
   	    * 2.1.2. [SAMBA](#id16)
   	    * 2.1.3. [LAMP](#id17)
            * 2.1.3.1. [Apache](#id18)
            * 2.1.3.2. [PHP](#id19)
            * 2.1.3.3. [Mysql](#id20)
            * 2.1.3.4. [Phpmyadmin](#id21)
            * 2.1.3.5. [Asignacion password a usuario root de mysql](#id22)
            * 2.1.3.6. [Asignacion HOST. Minidyndns](#id23)
        * 2.1.4. [Java](#id24)
    * 2.2. [Instalacion de software especifico](#id25)
   	    * 2.2.1. [ServerPIC](#id26)

# 1. Puesta en marcha<a name="id1"></a>
Se describe en este apartados los pasos a seguir para la puesta en marcha de la Raspberry
## 1.1. Instalación del sistema operativo<a name="id2"></a>
### 1.1.1 Descarga del sistema operativo<a name="id3"></a>
Se debe descargar desde el [Sitio oficial](https://www.raspberrypi.org/downloads/raspbian/)
Se puede descargar la versión de escritorio o la versión LITE. Para este proyecto es aconsejable utilizar una versión sin escritorio para optimizar el espacio ocupado por el SO.