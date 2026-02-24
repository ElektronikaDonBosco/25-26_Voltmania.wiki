# Logística del proyecto
## 1. Materiales Necesarios
### 2 placas Arduino Nano .[text](url)https://naylampmechatronics.com/blog/16_tutorial-basico-nrf24l01-con-arduino.html

 ​2 módulos de radio NRF24L01 (uno para el mando y otro para el coche).

 1 módulo de reconocimiento de voz SEN0539 (DFRobot).

 Coche con motores ( motor DC y un controlador de motor tipo TB6612FNG ).

 5 pulsadores (botón) y 1 LED con su resistencia (220 Ω Led y 10k pulsadores).

 Protoboard y cables Dupont (macho‑macho, macho‑hembra).

 Fuente de alimentación para el coche (batería) y para el mando (por ejemplo, power bank o batería 9V con regulador).

 Ordenador con Arduino IDE instalado.

##  2. Instalar Arduino IDE y preparar el entorno
### Descarga e instala Arduino IDE desde la web oficial de Arduino (elige tu sistema operativo).

Conecte un Arduino Nano al PC con cable USB.

En Arduino IDE, selecciona:

Herramientas → Placa → Arduino Nano.

Herramientas → Puerto → el puerto donde aparece tu Nano.

Pulsa en el icono de “Subir” con un ejemplo sencillo, por ejemplo:

Archivo → Ejemplos → 01.Basics → Blink.

Comprueba que el LED integrado del Nano parpadea, así sabes que todo está bien configurado.

## 3. Conectar los módulos NRF24L01
### Los NRF24L01 se comunican por SPI , así que los pinos son siempre los mismos (VCC, GND, CE, CSN, SCK, MOSI, MISO).

3.1. Conexión típica NRF24L01 a Arduino Nano
Para cada Arduino Nano (mando y coche), conecta:

NRF24L01 → Arduino Nano

VCC → 3,3 V (no usar 5 V).

Tierra → Tierra.

CE → D9 (digital 9, por ejemplo).
​
CSN (CS) → D10.

SCK→D13.

MOSI → D11.

MISO → D12.

Añade un condensador de 10 µF entre VCC y GND del NRF24L01 cerca del módulo para estabilizar la alimentación y proteger las antenas de picos de voltaje.
[text](url)https://www.youtube.com/watch?v=S4hNuRQiDcU&t=53s
​## 4. Probar la comunicación entre los dos Arduinos (test del LED con botón)
### Primero solo vas a encender un LED en el receptor cuando presionas un botón en el emisor, para comprobar que los NRF24L01 se comunican bien
### 4.1. Montaje del emisor (mando)
Conecte el NRF24L01 como en el punto 3.

Conecta un pulsador :

Un lado del botón a pin digital D4 del Arduino.

El otro lado del botón a GND.

Active la resistencia interna de pull‑up en el código (INPUT_PULLUP), así no necesita resistencia externa. [text](url)https://leantec.es/tutorial-arduino-modulo-nrf24l01/
​

Cuando presiona el botón, el pin D4 pasará de HIGH a LOW.
## 4.2. Montaje del receptor (coche, solo test con LED)
Conecte el NRF24L01 igual que en el mando.

Conecta el LED :

Ánodo (patilla larga) a un pin digital, por ejemplo D3, a través de una resistencia (220 Ω).

Cátodo (patilla corta) a GND.
## 4.3. Código base de comunicación
### En Arduino IDE instala la librería RF24 (de TMRh20):

Programa → Incluir biblioteca → Gestionar bibliotecas…

Busque “RF24” e instale TMRh20 .
​

### Usa los ejemplos de la librería (por ejemplo, “GettingStarted” o ejemplos de emisor/receptor) y adáptalos para enviar un valor cuando se presiona el botón.

Emisor: si botón pulsado → envía un número, por ejemplo 1.

Receptor: si recibe un 1 → enciende el LED.

Prueba: presione el botón en el mando y mire si el LED del receptor se enciende. Si funciona, la comunicación por radio está verificada.
## 5. Pasar de LED a control del coche
### Cuando la comunicación ya funciona, cambia el LED y el botón por los motores del coche y los controles que quieras en el mando, en este caso añadir el modulo SEN0539 ( Modulo de voz ).
### 5.1. Control del coche (receptor)
Sustituye el LED por la etapa de potencia de los motores Puente H TB6612FNG.

Los pinos que antes encendían el LED ahora activan los pinos del Puente H:

Por ejemplo:

A5 → STBY.

A0 → AIN1.

A1 → AIN2.

A2 → BIN1.

A3 → BIN2.

### En el código del receptor, cuando reciba un comando distinto, active los pinos correspondientes, por ejemplo:

Comando “5” → Adelante

Comando “7” → Atras.

Comando “9” → Izquierda.

Comando “8” → Derecha. [text](url)https://microbit.microlog.es/coche-radio-control/
## 5.2. Mando (emisor)
En el mando puedes usar varios botones, o un joystick, o simplemente empezar con:

Botón A → avanzar.

Botón B → retroceder.

Cada vez que detecta una pulsación, envía un número con el NRF24L01 (por ejemplo, “5”, “7”, “8”, “9”).

Ejemplo sencillo: pulsador en D2 → envía “5”. El coche recibe “5” y activa los pinos para avanzar.

## 6. Agregue el módulo de voz SEN0539 al mando
### El módulo SEN0539 te permite reconocer comandos de voz fuera de línea (sin Internet) y enviar esos comandos por radio al coche.
### 6.1. Conexión del SEN0539 a Arduino Nano
El SEN0539 puede usar I2C o UART. Para simplificar, usa UART :

SEN0539 → Arduino Nano

VCC → 5 V.

Tierra → Tierra.

TX → A4.

RX → A5.
### 6.2. Instalar librería del SEN0539
Descargue la librería de DFRobot para el módulo SEN0539 desde su wiki o GitHub (busca “DFRobot SEN0539 Arduino Library”).

En Arduino IDE:

Programa → Incluir biblioteca → Añadir biblioteca .ZIP…

Selecciona el archivo ZIP de la librería.

Abre un ejemplo de la librería para probar el reconocimiento de voz básica (por ejemplo, ejemplos que muestran cómo leer comandos reconocidos).[text](url)https://wiki.dfrobot.com/sku_sen0539-en_gravity_voice_recognition_module_i2c_uart
### 6.3. Entrenar o usar comandos
### ### El SEN0539 trae 121 comandos fijos (en inglés) y permite hasta 17 comandos personalizados .

Puedes entrenar palabras como “adelante”, “atrás”, “izquierda”, “derecha” siguiendo el ejemplo de la librería.

Cada comando tendrá un ID numérico (por ejemplo, 1, 2, 3, 4).

### En el código del mando:

Lee el ID del comando reconocido por el SEN0539.

Según el ID, envías el comando por NRF24L01:

Si ID = 1 → enviar “5”.

Si ID = 2 → enviar “7”.

Si ID = 3 → enviar “9”.

Si ID = 4 → enviar “8”.

Así, cuando dice “adelante”, el módulo de voz lo reconoce, el mando envía “5” al coche y el coche avanza.
## 7. Estructura básica de los programas.
### 7.1. Programa del mando (Arduino + NRF24L01 + SEN0539)
El programa del mando debe hacer:

Inicializar NRF24L01 (librería RF24).

Inicializar el SEN0539 por UART.

Lea el estado de los botones (para pruebas) y los comandos de voz.

Cuando detecte un botón o un comando de voz, envíe un mensaje por radio (“5”, “7”, “9”, “8”).

### 7.2. Programa del coche (Arduino + NRF24L01 + motores)
El programa del coche debe hacer:

Inicializar NRF24L01 en modo receptor.

Escuchar continuamente mensajes.

Cuando llega un mensaje, según el contenido:

Encender/apagar los pinos que controlan los motores (adelante, atrás, giro).

Colocar un botón para inicializar el modulo de voz.
