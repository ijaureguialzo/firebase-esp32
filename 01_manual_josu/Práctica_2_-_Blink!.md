# Práctica 2 - Blink!

## Página 1

Práctica 2: Blink!
Industria 4.0: IoT

Josu López Fernández
Licencia CC BY-SA 4.0

Egibide

Curso 2024-2025

## Página 2

Índice

Introducción .................................................. 2
    Objetivos .................................................. 2
    Material necesario ........................................ 2

Desarrollo de la práctica ................................. 3
    1. Creación de nuestro primer proyecto .................. 3
    2. Comunicación por el puerto serie ..................... 5
    3. Conexión de un LED externo .......................... 7
    4. Escritura PWM ......................................... 9
    5. LED RGB ............................................... 10
    6. Sensor DHT11/DHT22 ................................... 11
        Importar librería ..................................... 13
        Añadir la funcionalidad al programa ................. 14
    7. Esquemático del prototipo realizado ................ 15

Conclusión .................................................. 15

## Página 3

Introducción

En esta práctica vamos a crear nuestro primer proyecto para la placa de desarrollo.

Al igual que cuando aprendemos a programar nuestro primero programa suele ser un Hello World!, en el mundo de los dispositivos electrónicos nuestro primer programar suele llamarse Blink, donde haremos parpadear un LED.

Realizaremos una serie de modificaciones sobre ese primer proyecto para añadir diferentes funcionalidades.

Objetivos

• Aprender a controlar un LED en alta y en baja.
• Aprender a generar una salida PWM.
• Aprender a enviar información por el puerto serie.
• Aprender a conectar y leer un sensor de temperatura y humedad.

Material necesario

• Ordenador con Visual Studio Code y PlatformIO instalado.
• Placa ESP32 y cable microUSB.
• Protoboard.
• LEDs de diferentes colores.
• Resistencias.
• Sensor DHT11/DHT22
• Cables de conexión.

## Página 4

Desarrollo de la práctica

Para poder realizar esta práctica necesitaremos tener instaladas todas las herramientas de la práctica anterior: el driver de comunicación, Visual Studio Code, PlatformIO y Fritzing.

1. Creación de nuestro primer proyecto

Abrimos Visual Studio Code y nos vamos PIO Home. Vamos a la opción Projects y seleccionamos Create New Proyect.

![Pantalla de Visual Studio Code con la opción Create New Proyect resaltada](page_320_420_1000_600.png)

A continuación le damos un nombre a nuestro proyecto, seleccionamos la placa adecuada, fijamos el framework como Arduino y le damos a Finish.

## Página 5

Industria 4.0: IoT
Práctica 2: Blink!

![Ventana del software de desarrollo con el asistente de proyecto mostrando los campos para nombre, placa y framework](page_184_120_1207_482.png)

Una vez creado el proyecto nos aparecerán todos los ficheros que lo componen, de los cuales nos interesan principalmente dos: main.cpp donde irá nuestro código y platformio.ino donde está la configuración del propio proyecto.

![Explorador de archivos mostrando la estructura del proyecto con los siguientes directorios: Blink, .pio, .vscode, include, lib, src, test, .gitignore, platformio.ini](page_184_820_324_324.png)

A continuación vamos al main.cpp y ponemos lo siguiente (cuidado al copiar y pegar puesto que pueden aparecer caracteres raros que harán que el programa no pueda compilarse):

## Página 6

#include <Arduino.h>

void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
}

Nuestros programas tendrán dos funciones: setup() y loop(). La primera se ejecutará una sola vez y es donde inicializaremos todo lo que necesitemos; la segunda se ejecutará de forma continua durante la ejecución del programa en un bucle infinito.

Esto es lo único que se ejecutará en nuestro programa, puesto que aquí no tenemos nada por debajo, no hay un sistema operativo que se encargue de lanzar ni gestionar tareas. A este tipo de programación se la conoce como bare-metal.

Una vez tenemos nuestro programa en el fichero main.cpp, es hora de compilarlo y subirlo a la placa de desarrollo. Para ello, una vez enchufada nuestra placa al ordenador, utilizaremos los botones que aparecen en la parte inferior izquierda de la ventana.

![Botones de compilar y ejecutar en Arduino IDE](page_320_670_320_60.png)

Una vez realizados ambos pasos, ya tendremos el led de la placa parpadeando. Podemos probar diferentes valores de la función delay() para comprobar su funcionamiento.

2. Comunicación por el puerto serie

Lo siguiente que vamos a realizar es ver como podemos enviar datos desde el ESP32 al ordenador. Esto puede ser de utilidad para debug-ear el software si no funciona tal y como queremos.

Modificaremos el main.cpp de la siguiente manera:

## Página 7

#include <Arduino.h>

void setup() {
  Serial.begin(115200);
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  Serial.println("HIGH");
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  Serial.println("LOW");
  delay(500);
}

Y también el platformio.ini para establecer la velocidad de transmisión:

[env:esp32doit-devkit-v1]
platform = espressif32
board = esp32doit-devkit-v1
framework = arduino
monitor_speed = 115200

Una vez realizadas las modificaciones, compilaremos y programaremos en la placa el software, y a continuación nos conectaremos por terminal para ver la salida de la placa de desarrollo.

Con la información que tenemos ahora, tenemos que determinar si el LED que trae integrado la placa está conectado en alta o en baja (¿cuándo sacamos tensión por el GPIO del ESP32 luce o se apaga?).

## Página 8

3. Conexión de un LED externo

Ya hemos visto como parpadea el LED la placa, pero ahora lo que queremos es conectar un LED externo a una de los GPIO de la placa.

Para ello primero debemos determinar que GPIO podemos utilizar en base a la documentación/diagrama que tenemos. Los pines que están marcados en verde pueden usarse sin restricción tanto de entrada como de salida; los marcados en amarillo tienen algunas restricciones y los marcados en rojo no debemos utilizarlos.

![Diagrama de pines y conectores de la placa con colores que indican los pines disponibles para el usuario](page_370_420_808_370.png)

Tenemos más información al respecto en el siguiente enlace: https://lastminuteengineers.com/esp32-wroom-32-pinout-reference/

Lo siguiente que tenemos que saber es como funciona un LED. En el LED hay una caída de tensión que viene dada por el color (por ejemplo LED rojo 1.8V, LED verde o azul 3.0V). Además de ello, para no dañar el LED tenemos que limitar la corriente que circula por él a 20mA o 0.02A, por lo que tenemos que añadir una resistencia en serie al circuito.

## Página 9

Teniendo la tensión de la fuente y del LED, además de la corriente que tiene que circular, podemos calcular el valor de la resistencia mediante la ley de ohm:

\[
R = \frac{V_s - V_f}{I_f}
\]

Una vez determinado el valor de la resistencia, montaremos nuestro circuito. Primero añadiremos un LED que controlaremos en alta modificando el main.cpp de la siguiente manera:

#include <Arduino.h>

#define LED_1 ???

void setup() {
    Serial.begin(115200);
    pinMode(LED_1, OUTPUT);
}

void loop() {
    digitalWrite(LED_1, HIGH);
    Serial.println("HIGH");
    delay(500);
    digitalWrite(LED_1, LOW);
    Serial.println("LOW");
    delay(500);
}

Conecta el otro LED en baja y realiza las modificaciones oportunas en el software.

## Página 10

4. Escritura PWM

Tal y como hemos visto podemos encender y apagar los LEDs a nuestro antojo, pero estamos limitado a encenderlo y a apagarlo por completo, dado que las salidas de la placa son digitales.

Pese a ello, tenemos la opción de atenuar la salida mediante PWM (Pulse Width Modulation). Mediante esta técnica variamos el ancho del pulso (duty cycle) que está en alta y en baja muy rápido para encender y apagar el LED rápidamente, por lo que para la percepción del ojo humano el LED tendrá mayor o menor intensidad.

![Diagrama de PWM con diferentes duty cycle: 0%, 25%, 50%, 75%, 100%](page_320_624_1002_624.png)

## Página 11

Para ello, tendremos que modificar nuestro programa para establecer la salida del GPIO como analógica (es así como lo llama el framework Arduino, la salida sigue siendo digital pero aplicando PWM). La función analogWrite() recibe como parámetros el pin que queremos controlar y un valor con una precisión de 8 bits, es decir de 0 a 255.

#include <Arduino.h>

#define LED_1 ???

void setup() {
    Serial.begin(115200);
    pinMode(LED_1, OUTPUT);
}

void loop() {
    analogWrite(LED_1, ???);
    Serial.println("???");
    delay(500);
    analogWrite(LED_1, ???);
    Serial.println("???");
    delay(500);
}

¿Serías capaz de modificar el programa para que el LED vaya perdiendo intensidad poco a poco hasta estar apagado y a continuación vaya ganando intensidad poco a poco hasta estar encendido del todo de forma continua?

5. LED RGB

En la caja de material también disponéis de un LED RGB de cátodo común.

## Página 12

COMMON CATHODE (-)

Cathode (-)

Lower voltage
Current flow
Higher voltage

Conéctalo a la placa con las resistencias necesarias y modifica el programa para que el LED genere diferentes colores.

6. Sensor DHT11/DHT22

Hasta ahora hemos visto como conectar LEDs configurando para ello los GPIO como salidas digitales. Ahora queremos conectar un sensor de temperatura y humedad, por lo que tendremos que conectarlo a un GPIO como entrada.

La diferencia entre ambos sensores radica en varios aspectos, principalmente en el rango, la precisión y la resolución tal y como se muestra en la siguiente tabla:

## Página 13

<table>
  <tr>
    <th>Image</th>
    <th>DHT11</th>
    <th>DHT22</th>
  </tr>
  <tr>
    <td>Part Number</td>
    <td>DHT11</td>
    <td>DHT22</td>
  </tr>
  <tr>
    <td>Price</td>
    <td>$1 to $5</td>
    <td>$4 to $10</td>
  </tr>
  <tr>
    <td>Sampling period</td>
    <td>1 second</td>
    <td>2 seconds</td>
  </tr>
  <tr>
    <td>Current supply</td>
    <td>0.5 ~ 2.5 mA</td>
    <td>1 ~ 1.5 mA</td>
  </tr>
  <tr>
    <td>Operating voltage</td>
    <td>3 ~ 5.5 V</td>
    <td>3 ~ 6 V</td>
  </tr>
  <tr>
    <td>Temperature range</td>
    <td>0 ~ 50 °C (+/-2 °C)</td>
    <td>-40 ~ 80 °C (+/-0.5° C)</td>
  </tr>
  <tr>
    <td>Humidity range</td>
    <td>20 ~ 90% (+/-5%)</td>
    <td>0 ~ 100% (+/-2%)</td>
  </tr>
  <tr>
    <td>Body size</td>
    <td>15.5mm x 12mm x 5.5mm</td>
    <td>15.1mm x 25mm x 7.7mm</td>
  </tr>
  <tr>
    <td>Resolution</td>
    <td>Humidity: 1%<br>Temperature: 1°C</td>
    <td>Humidity: 0.1%<br>Temperature: 0.1°C</td>
  </tr>
</table>

Los sensores, tal y como se muestran en la tabla superior, no pueden ser conectados directamente a la placa de desarrollo, necesitan una resistencia entre la línea de datos y el GPIO. En nuestro caso, los sensores ya disponen de dicha resistencia en un PCB por lo que podemos enchufarlos directamente.

La comunicación entre el sensor y la placa es serie y sigue el protocolo que se explica a continuación:

![Diagrama del protocolo DHT11/DHT22, mostrando los tiempos de latencia y la estructura de los datos](page_370_1012_1042_312.png)

## Página 14

DHT11 / DHT22 Data Format
MSB is sent first
RHIntegral RHDecimal TIntegral TDecimal Checksum
1st Byte ... 5th Byte
RH = Relative Humidity in %, T = Temperature in Deg.C

Sin embargo, al estar utilizando el framework Arduino, podemos hacer uso de una librería que se encargue del manejo del protocolo entre la placa y el sensor de una forma muy sencilla.

Importar librería

Lo primero que tendremos que hacer por lo tanto es importar la librería en nuestro proyecto. Para ello, iremos a PIO Home -> Libraries -> buscamos DHT11 -> seleccionamos DHT sensor library by Adafruit -> Add to project -> seleccionamos nuestro proyecto y pulsamos Add.

## Página 15

Industria 4.0: IoT
Práctica 2: Blink!

![Ventana del IDE con la librería DHT sensor library seleccionada y el botón 'Add to Project' resaltado](page_222_180_1102_601.png)

Este proceso que hemos hecho se verá reflejado en el fichero platformio.ini, de hecho, también podíamos haberlo hecho directamente en dicho fichero.

[env:esp32doit-devkit-v1]
platform = espressif32
board = esp32doit-devkit-v1
framework = arduino
monitor_speed = 115200
lib_deps = adafruit/DHT_sensor_library@^1.4.6

Añadir la funcionalidad al programa

Lo siguiente que tenemos que hacer es inicializar el sensor y leer sus valores para enviarlos por el puerto serie al PC. Aquí tienes un programa básico que realiza dichas tareas. Tomándolo como base, modifica tu proyecto para que cada 5 segundos envíe tanto la temperatura como la humedad, pero manteniendo la funcionalidad de los LEDs anterior.

## Página 16

#include <Arduino.h>
#include <DHT.h>

#define DHTPIN ???
#define DHTTYPE DHT???

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  Serial.print("Temperature: ");
  Serial.println(dht.readTemperature());
  Serial.print("Humidity: ");
  Serial.println(dht.readHumidity());
  delay(1000);
}

Finalmente, modifica el programa para que el color del LED RGB varíe en función tanto de la temperatura como de la humedad.

7. Esquemático del prototipo realizado

Finalmente, realiza un esquemático con la herramienta Fritzing que tendrás que entregar en Moodle con todo el trabajo realizado. Para ello tendrás que importar el símbolo de la placa de desarrollo que se encuentra en Moodle.

Conclusión

Hemos aprendido el funcionamiento básico de un programa mediante el framework Arduino, a conectar LEDs a la placa de desarrollo, controlarlos de manera digital y analógica, a conectar un sensor de temperatura y humedad y a enviar datos desde la placa al ordenador.

