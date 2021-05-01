Este reporte no entra en la descripción especifica de cada linea dado a los comentarios con los que ya viene el código cargado. Este reporte sirve como una resumen general de las soluciones implementadas para cada uno de los incisos del examen.

En el inicio del código se encuentran las librerías necesarias para controlar la pantalla OLED, utilizar el I2C para comunicarnos con la memoria y pantalla, realizar delays, etc.

``` python
#Libreria I2C
import smbus
import time
#Librerias OLED
import board
import digitalio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
```

En las lineas de la configuración de la pantalla y la memoria lo más importante fue la asignación de las direcciones asociadas a cada dispositivo.

``` python
#Configuracion OLED
oled_reset = digitalio.DigitalInOut(board.D4)
WIDTH = 128
HEIGHT = 32 
BORDER = 5
i2c = board.I2C()
oled = adafruit_ssd1306.SSD1306_I2C(WIDTH, HEIGHT, i2c, addr=0x3C, reset=oled_reset)

#Configuracion I2C EEPROM
bus = smbus.SMBus(1)
i2c_addr = 0x50 #Direccion de la memoria 24LC256 devuelta por el comando i2cdetect -y 1
```
Para el primer punto del examen declaramos una lista vacía a la cual le agregamos los datos conforme el usuario los va ingresando, esta acepta el ingreso de 20 datos. Al terminar de ingresarse los datos a la lista, se escriben los 20 datos a las primeras 20 direcciones de memoria. Para esto vamos recorriendo la lista con un indice. Al estar en el elemento deseado pasamos el contenido para que sea escrito en la localidad seleccionada en ese momento de la memoria eeprom.

``` python
#1

primos = [1,2,4,6,10,12,16,18] #Lista de numeros primos ajustados al inicio de las localidades con un valor de 0
multiplos = [2,5,8,11,14,17] #Lista con numeros de las localidades multiples de 3 ajustadas al inicio de las mismas con un valor de 0
resultados = [20,21,22,23] #Lista con numeros de las localidades resultado de 3 ajustadas al inicio de las mismas con un valor de 0
numero_datos = 20 #Numero de datos a ser ingresados por el usuario
datos = [] #Lista en la que se guardan los datos ingresados por el usuario
nuevos = [] #Lista en la que se guardan los datos a reemplazar en las localidades de resultados
print("Escriba los " + str(numero_datos) + " datos a guardar")
for g in range (numero_datos): #Se van adicionando los datos ingresados a la lista de datos.
	entrada = int(input())
	datos.append(entrada)

#Se escriben los elementos de la lista de datos a la memoria 24LC256
data = 0
write_addr = 0x0000 #Se inicia la escritura desde la primera localidad en la memoria
for x in range (numero_datos):
	L_Bye_Data = [write_addr, datos[data]]
	bus.write_i2c_block_data(i2c_addr, 0x0000, L_Bye_Data)
	data = data + 1 #Aumenta en uno el valor del indice que recorre la lista de datos
	write_addr += 1 #Aumenta en uno el valor del indice que recorre las localidades de memoria
	time.sleep(0.01) #Se utiliza un delay con el fin de no provocar errores al leer la memoria en las siguientes lineas de codigo.
```



``` python

```