# Para poder programar un Sensor de color LEGO Spike en Python tenemos que saber que el módulo `color_sensor`, el cuál te permite escribir código específicos o la intensidad de luz reflejada. 
## Para utilizar el módulo Sensor de Color, añade la siguiente instrucción de importación a tu proyecto:

`import color_sensor`

Todas las funciones del módulo deben llamarse `color_sensor` como un prefijo así:

`color_sensor.reflection(port.A)`

La última versión del Sensor de Color detecta estos colores:

* Rojo
* Verde
* Azul
* Magenta
* Amarillo
* Naranja
* Azul celeste
* Negro
* Blanco

Además el Sensor tiene sus funciones en Python las cuáles son, _color, reflection, rgbi._

## Color:
color(port:int) -> int

Devuelve el valor del color detectado. Utiliza el módulo `color` para asignar el valor de un color a otro específico:

`import color_sensor`

`from hub import port`

`import color`

`if color_sensor.color(port.A) is color.RED:`
   
  `print("Red detected")`

# Parámetros en ésta función:

port: int

Un puerto submódulo `port` en el módulo `hub`

## Reflection:
reflection(port: int) -> int

Obtiene la cantidad de luz reflejada (0-100%).

# Parámetros en el módulo "Reflection":

port: int 

Un puerto submódulo `port` en el módulo `hub`

## Rgbi:
rgbi(port: int) -> tuple[int, int, int, int]

Obtiene la intensidad y la de los colores verde, rojo y azul.

Devuelve tuple[red: int, green: int, blue: int, intensity: int]

## Parámetros en la función "Rgbi":

port: int


Un puerto de submódulo `port` en el módulo `hub`

A continuación dejare un ejemplo de un seguidor de línea utilizando los Sensores de Colores de LEGO Spike en modo "Color" contemplando 4 casos
* Doble Blanco 
* Blanco y Negro
* Negro y Blanco
* Negro y Negro