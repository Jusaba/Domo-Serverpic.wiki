El dispositivo Sensor es un dispositivo más de los que se pueden conectar a Serverpic y que tiene como objetivo medir ciortos parametros físicos ( temperatura, viento, luz, .. ) y mandar los datos leidos al servidor, al mismo tiempo, vigilar que el valor esta entre ciertos limites y mandar un pushover u ordenes a una lista de clientes avisando de la circunstancia .

Como el resto de modulos específicos utiliza las librerías de Serverpcic. El programa del dispositivo,  **ino*,* tiene los bloques de cualquier otro módulo.

La particularidad más significativa de **ino** es que carga una clase para cada tipo de sensor. Las clases son muy similares entre si, practicamente lo unico que varia es el tipo de datos que se amenjan para el sensor, por ejemplo la temperatura es float y el viento int.

En una primera version se ha contemplado un sensor de temperatura en torno al chip DS18B20 y un anemometro analógico, por lo que se han creado las clases SENSORDS18B20 y SENSORDS18B20, se iran añadiendo otros sensores aunque las clases serán una copia de las mencionadas.
