Welcome to the 25-26_Voltmania wiki!
# Arduino Nano 
### El Arduino Nano es una placa de desarrollo basada en el microcontrolador ATmega328P. Es una versión compacta del Arduino Uno, diseñada para proyectos donde se necesita menor tamaño pero las mismas funcionalidades principales.

### Es muy utilizado en proyectos de robótica y automatización, debido a su diseñño y funcionalidad hemos escogido este microcontrolador para nuestro coche controlado por radio frecuencia y comandos de voz. 
### [text](url) 
[pin.pdf](https://github.com/user-attachments/files/25482900/pin.pdf)

![alt](url)
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/2f460004-1c47-43eb-91aa-f4cb312cd1a7" />
<img width="715" height="451" alt="image" src="https://github.com/user-attachments/assets/c9ee3c5a-2bc0-4da6-87c7-b3e9b29e0989" />

## CARACTERISTICAS PRINCIPALES 
### Microcontrolador: ATmega328P

Voltaje de operación: 5V

Voltaje de entrada: 7V – 12V (por pin VIN)

Pines digitales: 14 (6 con PWM)

Pines analógicos: 8

Memoria Flash: 32 KB

Velocidad de reloj: 16 MHz

Conexión mini-USB
## ¿ PARA QUE SIRVE ?
### El Arduino Nano actúa como el "cerebro" del proyecto. Se encarga de:

Leer sensores

Procesar datos

Controlar motores

Comunicarse con otros módulos (como el NRF24L01 Y SEN0539)

Ejecutar comandos programados en el código

En el coche RC:

🚗 Controla los motores mediante un driver de motores

📡 Se comunica por radio frecuencia

🎤 Procesa o ejecuta los comandos de voz recibidos

# Antenas NFR24L01 
## Comunicación por radio frecuencia 
![alt](url)
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/abd040be-ad7d-44d1-b9b1-87942cc36376" />
<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/823858a6-540c-42f0-a5f6-f890551fdb75" />
### El NRF24L01 es un módulo transceptor de radio frecuencia que trabaja en la banda de 2.4 GHz. Se utiliza para comunicación inalámbrica entre microcontroladores, en nuestro poryecto dos placas de arduino Nano.

En este proyecto del coche controlado por radio frecuencia y comandos de voz, este módulo permite enviar las órdenes desde el control (emisor) hacia el coche (receptor) sin necesidad de cables.
## ¿ Cómo funciona el m'odulo NFR24L01 ?
### Este modulo es un transceptor, es decir puede trasmitir y recibir datos.
Funciona mediante comunicación SPI (Serial Peripheral Interface) y puede alcanzar distancias aproximadas de:

10–20 metros (versión básica con antena integrada)

Hasta 100+ metros (versión con antena externa y amplificador)

Características principales:

Frecuencia: 2.4 GHz

Velocidad de datos: 250 kbps, 1 Mbps y 2 Mbps

Bajo consumo de energía

Comunicación bidireccional

Hasta 6 canales de recepción simultáneos
## Pines de comunicación 
### El modulo tien 8 pines:
### GND ( Tierra )
### VCC ( Alimentación 3.3v )
### CE ( Activa transmisión o recepción )
### CSN ( Selección del dispositivo SPI )
### SCK ( Reloj SPI )
### MOSI ( Datos desde el microcontrolador al módulo )
### MISO ( Datos desde el módulo al microcontrolador )
### IRQ ( Interrupción opcional )
### ⚠️ IMPORTANTE:
El módulo funciona a 3.3V, si se conecta a 5V puede dañarse.
Se recomienda usar un capacitor de 10µF a 100µF entre VCC y GND para evitar fallos por ruido eléctrico.

# MODULO DE VOZ SEN0539
### El SEN0539 es un módulo de reconocimiento de voz offline fabricado por DFRobot.

### Permite controlar proyectos electrónicos mediante comandos de voz sin necesidad de conexión a internet, lo que lo hace ideal para sistemas autónomos como mi coche controlado por radio frecuencia.
![alt](url) 
<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/f31d061c-06a9-4564-b6df-5f2f9ff6ccc7" />
## ¿ QUE HACE ESTE MÓDULO ?
### El SEN0539:

###  Reconoce comandos de voz previamente definidos

 Procesa la voz internamente (no necesita WiFi)

 Envía el resultado al microcontrolador (por I2C o UART)

 Funciona con 3.3V – 5V

### Es capaz de reconocer decenas de comandos configurables, como por ejemplo:

"Avanzar"

"Retroceder"

"Izquierda"

"Derecha"

"Detener"

## ⚙️ Características principales

Reconocimiento de voz offline

Compatible con Arduino, ESP32 y otros microcontroladores

Comunicación por I2C o UART

Bajo consumo energético

Alta precisión en ambientes con poco ruido

# DISEÑO PCBS
## Diseño de placa coche
![alt](url)
<img width="386" height="297" alt="image" src="https://github.com/user-attachments/assets/7df32f02-5601-4bfe-8853-b48fe951630f" />

## Diseño de placa mando 
![alt](url)
<img width="415" height="302" alt="image" src="https://github.com/user-attachments/assets/11cc01e3-c03a-46cc-96b8-2317d4ccc4c4" />

