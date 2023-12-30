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

```python
#Zona de Importaciones aquí abajo
from hub import light_matrix,port
import runloop,color_sensor, color
import motor_pair

#Aquí creamos una variable de los Sensores de Color derecho e izquierdo los cuáles son 0 y 1.
sensor_i=0
sensor_d=1

#Luego colocamos una "Función Asincrónica" la cuál es la función principal del programa.
async def main():

#Acá defino el par de motores 1, los cuáles están colocados en los puertos 4 y 5.
    motor_pair.pair(motor_pair.PAIR_1, 4, 5)
   #Luego hicimos un ciclo "While Verdadero"
    while True:

       #Aquí puse un "if" el cuál dice que si el sensor de color de la izquierda detecta "Blanco" y el sensor de color de la derecha detecta "Blanco" el 
       #el par de motores se mueven recto es decir (0,0).

        if color_sensor.color(sensor_i) is color.WHITE and color_sensor.color(sensor_d) is color.WHITE:
            motor_pair.move(0,0)
       
       #Aquí coloqué un "elif" el cuál dice que si el Sensor de color izquierdo detecta "Blanco" y el Sensor de color detecta "Negro" 
       #el par de motores se mueven uno acelerando y el otro girando 90 en el valor de "Steering" es decir "Giro".  
        elif color_sensor.color(sensor_i) is color.WHITE and color_sensor.color(sensor_d) is color.BLACK:
            motor_pair.move(0,90)
        
        #En este otro elif se dice que si el Sensor de color izquierdo detecta "Blanco" y el Sensor de color derecho detecta "Negro"
        #el par de motores se mueven uno acelerando y el otro girando -90 en el valor de Steering.
        elif color_sensor.color(sensor_i) is color.BLACK and color_sensor.color(sensor_d) is color.WHITE:
            motor_pair.move(0,-90)
        
        #Aquí se indica que si el Sensor de color izquierdo detecta "Negro" y el Sensor de color derecho detecta "Negro"
        #el par de motores se mueven recto es decir (0,0)    
        elif color_sensor.color(sensor_i) is color.BLACK and color_sensor.color(sensor_d) is color.BLACK:
            motor_pair.move(0,0)              
        
        #Finalmente en este else se detiene el par de motores es decir (0,0)
        
        else:
            motor_pair.stop(0)
        

runloop.run(main())

```
En este ejemplo podrán ver un Seguidor de Línea proporcionado de un solo Sensor de Color:

```python
from hub import light_matrix
import runloop
import motor_pair
import color_sensor
import math
import time
from hub import port

async def main():
    # write your code here
    await light_matrix.write("Hi!")
    motor_pair.pair(motor_pair.PAIR_1,port.C,port.D)
    start_time = time.ticks_ms()
    while time.ticks_ms() - start_time < 5000:
        motor_pair.move(motor_pair.PAIR_1,(math.floor(-3/5)*color_sensor.reflection(port.B)+30),velocity=280)
        #steering uses gradient/intercept method line equation y = mx + b
        #y = steering value, x = light reflection, b = steering value when reflection is = 0
        #when sensor = 50, steering = 0
        #when sensor = 0, steering = 30
        #when sensor = 100, steering = -30
        #steering = (m * reflected light) + 30
        #m = -100 / 60 = -3/5
        
    motor_pair.stop(motor_pair.PAIR_1)

runloop.run(main())
``` 
