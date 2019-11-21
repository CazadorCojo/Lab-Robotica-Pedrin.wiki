# Tutorial: primeros pasos en Arduino UNO ejemplos Básicos
## Laboratorio Tópicos de la Especialidad: Robótica 
### by CazadorCojo73

_Nota: Para esta primera parte de  la Expereicia, esta wiki esta orientada a modo Tutotial Didactico, para un mejor entendimiento del uso del codigo, luego, las siguientes carpetas de este repositorio seran ocupando secamente el codigo de Arduino._

# Primeros pasos:
Este primer acercamiento al código de Arduino es llevado a acabo por la experimentación, debes tener en pirmer lugar:

1-Arduino UNO //1- resistencia (44 kOhm) //1-Placa de pruebas (protoboard) //1-led //1-Potensiometro//Multiples -cables 


Se debe tener instalada la versión de ordenador de Arduino ***1.8.10*** ya que trabajaremos con los ejemplos básicos que se encuentran guardados en la memoria.
Una vez instalado el programa, debes conectar el  Arduino a tu equipo, esto puede tardar unos minutos, puedes reconocer en que modelo de Arduino quieres trabajar, nosotros elijaremos Arduino UNO.

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202%20-1.PNG)

Una vez seleccionado el modelo se debe reconocer el puerto donde está conectado el Arduino, nos dirijamos a ***herramientas*** y seleccionamos el ***puerto*** (COM3) donde esté conectado Arduino.

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202%20-2.PNG)

Luego nos dirigimos a ***Archivo*** para buscar ***Ejemplos*** y seleccionar los ejemplos ***0.1 básicos***: ***Blink*** ***(parpadeo)***, y es aquí donde trabajaremos, en primer lugar se debe entender que se desea hacer parpadear el led, por lo que el código que usted está viendo es el código base, por lo que tenemos que modificarlo.

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202%20-3.PNG)

Se debe reemplazar ***LED_BUILTIN***  por **13**, en la función ***PinMode**, esto significa que para el ***PIN 13*** en Arduino UNO será una salida. Luego se puede variar (en milisegundos) el encendido y pagado del ***LED***, con las funciones ***delay (xxxx)*** , por defecto  esta encendido y apagado cada 1 segundo, pero usted puede variar para ejercitar.

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202%20-4.PNG)

Una ves modificado el código, debe verificar, y subir al Arduino UNO.

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202%20-5.PNG)

Se deben conectar mediante los cables disponibles al ***PIN 13*** (observa tu placa Arduino) y a la tierra ***(GND)*** Para realizar un circuito en la ***protoboard***, donde el circuito debe ser el siguiente: PIN13-cable-Protoboard-resistencia-LED-retorno a GND.
El montaje realizado se presenta a continuación junto la representación del circuito:

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202-%207.PNG)

**Uso Del Potenciometro**

Para una segundo ejercicio, ocuparemos el potenciómetro, y como lo anterior ocuparemos el ejemplo básico ***AnalogReadSerial***, aquí debemos modificar el código: la idea es variar la resistencia que presenta el potenciómetro y que sea una entrada en el código; ubicar el LED:
Usaremos una entrada análoga A0, PIN 13 y GND para la realización de este ejemplo:

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202-%208.PNG)

El Circuito al que se desea llegar es:

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202.%203.PNG)

Nuestro montaje es:

![](https://github.com/CazadorCojo/Lab-Robotica-Pedrin/blob/master/Informe%202/Imagenes/lab%202.%204.PNG)


Revisar codigos:
carpeta blink y AnalogReadSerial