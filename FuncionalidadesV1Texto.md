### Comandos Genericos del Servidor<a name="id1"></a>

- firmwares

	Lista los firmwares registrados para cada uno de los dispositivos

- usuarios

	El Servidor devuelve un listado con todos los dispositivos conectados a el.
	El formato de la información es el siguiente:
			
			cliente-:-servidor-:-fecha-:-UC-:-VF -:-UV-:-AD-:-TD

			cliente.- Nombre del usuario
			servidor.- Servidor dobnde está conectado este cliente 
			fecha.- Fecha y hora a la que se proporciona la informacion
			UC.- Ultimo comando tramitado por el cliente
			VF.- Número de versión de firmware del cliente
			UV.- Ultimo valor enviado/recibido por/del cliente
			AD.- Nombre del cliente push/telegram al que notificar el aviso desconexión
			TD.- Tipo de dispositivo para HomeKit

- servidores

	El Servidor devuelve un listado con los servidores conectados al ‘mundo’ al que pertenece el usuario 
	que lo solicita.
	El formato de la información es el siguiente:

			servidor-:-IP-:CC -:-fecha-:-VF

			servidor.- Nombre del servidor
			IP.- Dirección IP del servidor
			CC.- Número de clientes conectados a ese servidor
			fecha.- Fecha y hora a la que se proporciona la informacion
			VF.- Versión de firmware del servidor 

- broadcast

	broadcast-:<Texto Mensaje>  

	Manda a todos os usuarios conectados al servidor el texto <Texto Mnesaje>

- info	

	Manda un broadcast con el texto #Info
	Los dispositivos conectados al servidor, responden al comando #Info proporcionando información del 
	dispositivo
	La información que transmite el dispositivo se detalla en la librería Serverpic


- avisodesconexion

	Habilita a un dispositivo para enviar avisos push o telegram de desconexion/conexión del dispotivo
	Cuando el dispositivo está habilitado, el servidor mandará un aviso Push/Telegram cuando se desconecte 
	o reconecte al 'mundo' que pertenece

			avisodesconexion-:-<Dispositivo>-:-<on/off>-:-<CP/CT>

			Dispositivo.- Nombre del cliente al que se le desea implementar el servicio
			On/off.- Habilita/deshabilita el servicio para este cliente
			CP/CT.-	Cliente Push/Telegram al que notificar la conexión/desconexion 

```
### Comandos Genericos del Cliente<a name="id2"></a>
Relación de comandos genéricos para  los usuarios/dispositivos
Los dispositivos, cuando se conectan se comportan como un usuario más del sistema por lo que, cuando en estos 
comandos nos referimos a usuarios, lo hacemos de forma genérica, entre los usuarios se encuentran los dispositivos.

```
- mensaje

	mensaje-:-<Usuario>-:-<Texto Mensaje>

	Manda al usuario 'Usuario' el texto 'Texto Mnesaje'

		Usuario Julian manda      mensaje-:-Pepe-:-Hola
		Usuario Pepe recibe       Julian-:-Hola

- Latido

	El Servidor devuelve Ok al dispositivo que le manda el texto Latido
	Sirve m para mantener la conexión con el servidor pues, tras 4 minutos sin actividad de un dispositivo, el 
	servidor cierra el socket y lo elimina de la lista activa
	Existe la opcion de enviar 

		Latido-:-<Version firmware>

	El servidor memorizará la versión de firmware 'Version firmware' para ese dispositivo

- exit

	El servidor cierra el socket del cliente que lo envia y lo elimina de la lista de usuarios activos

- buzon

	El servidor remite al dispositivo que lo solicita el ultimo mensaje que se le envio cuando estaba 
	desconectado

- nombre

	Devuelve el nombre del servidor al que esta conectado el dispositivo  
```
### Listas<a name="id3"></a>
Las listas se utilizan para agrupar varios clientes/dispositivos como un solo dispositivo
A un grupo de dispositivos se le asigna un nombre de lista de forma que cualquier comando mandado a la lista
se envia a todos los componentes de la misma


```
- lista

	Crea lista de broadcast de dispositivos

  	  	Opciones:

			lista-:-anadir-:-<Nombre Lista>-:-<Nombre Usuario> .- Añade un usuario a la lista
			lista-:-eliminar-:-<Nombre Lista>-:-<Nombre Usuario> .- Borra un usuario de la lista
			lista-:-info .- Devuleve relación de listas creadas
			lista-:-eliminar-:-<Nombre Lista> .- Elimina una lista
```
