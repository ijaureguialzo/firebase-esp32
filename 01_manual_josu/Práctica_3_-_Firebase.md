# Práctica 3 - Firebase

## Página 1

Práctica 3: Firebase
Industria 4.0: IoT

Josu López Fernández
Licencia CC BY-SA 4.0

Egibide

Curso 2024-2025

## Página 2

Índice

Introducción ......................................................... 2
    Objetivos .......................................................... 2
    Material necesario ............................................. 2

Desarrollo de la práctica ............................................. 3
    1. Creación de proyecto en Firebase ............................. 3
        Autentificación ............................................. 3
        Realtime Database .......................................... 4
        API Key ..................................................... 4
    2. Importar el proyecto en Visual Studio Code .................. 5
    3. Desarrollo y validación de las funcionalidades ............... 7
        Requisitos funcionales ..................................... 7
        Modelo de datos ........................................... 8
        Enlaces de interés ......................................... 9
    4. Esquemático del prototipo realizado .......................... 9
    5. Mejoras sobre el proyecto ................................... 9

Conclusión .......................................................... 10

## Página 3

Introducción

En esta práctica vamos a conectar nuestra placa de desarrollo con Google Firebase, de forma que podamos leer y escribir datos en la Real Time Database que ya se ha visto en anteriores formaciones.

Partiremos de un programa donde se escriben y leen una serie de valores y lo tendremos que modificar para añadir las funcionalidades que hemos desarrollado en la anterior práctica, tales como el manejo de los LEDs y la lectura del sensor DHT11/DHT22.

Objetivos

• Aprender a conectar la placa de desarrollo a una red WiFi.
• Aprender a conectar la placa a la plataforma cloud Firebase.
• Aprender a enviar información a la RTDB de Firebase.
• Aprender a recibir información de la RTDB de Firebase.
• Aprender un manejo básico de un sistema de control de versiones.

Material necesario

• Ordenador con Visual Studio Code y PlatformIO instalado.
• Placa ESP32 y cable microUSB.
• Protoboard.
• LEDs de diferentes colores.
• Resistencias.
• Sensor DHT11/DHT22
• Cables de conexión.
• Cuenta en la plataforma cloud Firebase.

## Página 4

Desarrollo de la práctica

Partiremos de todo el conocimiento previo, tanto de este curso como del curso de bases de datos para poder realizar todas las partes de esta práctica.

1. Creación de proyecto en Firebase

Desde la consola de Firebase (https://console.firebase.google.com/) crearemos un nuevo proyecto siguiendo las instrucciones del curso de bases de datos.

Comencemos con el nombre de tu proyecto
Nombre del proyecto
firebase-iot

Únete al Programa para desarrolladores de Google para enriquecer tu experiencia como desarrollador con acceso a asistencia de IA, recursos de aprendizaje, insignias de perfil y mucho más.

¿Ya tienes un proyecto de Google Cloud?
Agregar Firebase al proyecto de Google Cloud

Continuar

Autentificación

A continuación estableceremos la autenticación anónima a nuestro proyecto, dirigiéndonos para ello a Compilación -> Authentication -> Método de acceso -> Anónimo -> Habilitar -> Guardar.

## Página 5

Realtime Database

El siguiente paso será crear una base de datos en tiempo real (RTDB) en Firebase. Para ello iremos a Compilación -> Realtime Database -> Crear una base de datos -> Bélgica -> Siguiente -> Comenzar en modo de prueba -> Habilitar. Al acabar estos pasos obtendremos la URL de la base de datos que necesitaremos más adelante.

https://fir-iot-90c25-default-rtdb.europe-west1.firebasedatabase.app

API Key

El último paso en la plataforma Firebase será obtener el API Key de nuestro proyecto, dirigiéndonos para ello a la Configuración del proyecto:

## Página 6

2. Importar el proyecto en Visual Studio Code

La base que emplearemos para desarrollar nuestro proyecto se encuentra en un repositorio de GitHub.

En dicho repositorio hay un proyecto ya creado y configurado para nuestra placa de desarrollo, con las librerías necesarias para comunicarse con Firebase y con código de ejemplo para escribir datos en la RTDB. Además de ello, también se incluyen las funciones necesarias para obtener la hora local desde un servidor NTP y convertirla a formato timestamp UNIX.

Para importar el proyecto, tenemos que cerrar el Workspace que ya tenemos abierto en VSCode (File -> Close Workspace) o directamente abrir una nueva ventana (File -> New Window). A continuación seleccionaremos Clone Git Repository..., pegaremos en la barra superior la URL del repositorio (https://github.com/josu-lopez/Firebase-IoT) y seleccionaremos la opción Clone from URL:

## Página 7

Nos pedirá la carpeta de destino donde clonar el repositorio, así que elegiremos la misma donde tenemos los demás proyectos (C:\USUARIO\Documentos\PlatformIO\Projects\). Cuando acabe, elegiremos la opción para abrir el repositorio recién clonado para acceder a su contenido. En este momento, analizaremos el contenido de los ficheros platformio.ini y main.cpp para entender como funciona.

Dentro del main.cpp tenemos diferentes apartados: importación de librerías, definiciones necesarias para el funcionamiento de las librerías, la función de setup() donde inicializamos todo lo necesario y la función loop() donde periódicamente enviamos unos valores a Firebase, además de leer otros valores de la RTDB (tendremos que crearlos a través de la consola de Firebase para ver los resultados correctos).

Para poder ejecutar el proyecto y ver que tanto la placa se conecta correctamente a la red WiFi como que envía datos a la RTDB, tenemos que modificar las siguientes definiciones con nuestros datos:

// WiFi credentials
#define WIFI_SSID "YOUR_SSID"
#define WIFI_PASSWORD "YOUR_PASSWORD"

## Página 8

// Firebase API key
#define API_KEY "YOUR_API_KEY"

// Firebase RTDB URL
#define DATABASE_URL "YOUR_RTDB_URL"

Una vez realizadas dichas modificaciones, compilamos el código, lo subimos a la placa de desarrollo y nos conectamos Serial Monitor para ver si todo funciona correctamente. También comprobaremos a través de la consola de Firebase si los datos se escriben en la RTDB correctamente.

https://fir-iot-90c25-default-rtdb.europe-west1.firebasedatabase.app/
  └── test
      ├── boolean: true
      ├── float: 79.01
      ├── int: 2
      └── string: "KAIXO!"

3. Desarrollo y validación de las funcionalidades

Una vez hemos adquirido tanto los conocimientos de esta práctica como los de la anterior, es hora de juntarlos para crear nuestro proyecto.

Requisitos funcionales

La proyecto a desarrollar ha de cumplir los siguientes requisitos:

• Además del ESP32, tenemos que conectar el sensor DHT11/DHT22, un LED normal en baja, otro en alta y un LED RGB en alta, junto a todos los demás componentes que necesitemos para su correcto funcionamiento.
• Debe inicializar todos los periféricos y librerías que vayamos a utilizar.
• Debe conectarse a la red WiFi del centro.
• Debe leer periódicamente los valores de humedad y temperatura del sensor DHT11/DHT22 y enviarlos a la RTDB de Firebase, creando un histórico de valores

## Página 9

identificados con un timestamp.
• Debe calcular el estado de confort del ambiente en base a los valores de temperatura y humedad leídos del sensor (bueno/malo en base a los criterios que establezcais). Dicho valor ha de ser enviado a la RTDB de Firebase y además mostrarlo mediante el LED en alta.
• Debe leer periódicamente desde la RTDB de Firebase el estado del LED y actuar sobre el LED de la placa en consecuencia teniendo en cuenta que este está conectado en baja.
• Debe leer periódicamente desde la RTDB de Firebase los valores RGB y actuar en consecuencia sobre el LED RGB conectado a la placa.
• El periodo de las operaciones de escritura de un minuto y el de las operaciones de lectura de 3 segundos.

Modelo de datos

Este será el modelo de datos de la Realtime Database de Firebase:

/
|--sensor/
|   |--<timestamp>/
|   |   |--confort: string
|   |   |--humedad: number
|   |   |--temperatura: number
|   |   |--timestamp: string
|--actuador/
|   |--led: boolean
|   |--rgb/
|   |   |--blue: number
|   |   |--green: number
|   |   |--red: number

Cada minuto se generará una nueva estructura dentro de sensor identificada por un timestamp en formato UNIX. Dentro, además de los demás valores, se deberá almacenar un timestamp en formato ISO.

Ejemplo del timestamp o marca de tiempo:

## Página 10

• Formato ISO 8601: 2025-05-05T23:09:15.
• Formato UNIX: 1746486555 (segundos desde las 00:00 del 1 de enero de 1970).

En el código de ejemplo tenéis las funciones necesarias para obtener el timestamp en formato UNIX.

Enlaces de interés

• Obtener la hora y fecha actuales: https://randomnerdtutorials.com/esp32-date-time-ntp-client-server-arduino/
• Conversor de formatos de timestamp: https://www.timestamp-converter.com/
• Librería de Firebase para ESP32: https://github.com/mobizt/Firebase-ESP-Client
• Tutorial sobre el manejo básico de la RTDB de la librería: https://web.archive.org/web/20250412235501/https://randomnerdtutorials.com/esp32-firebase-realtime-database/#esp32-store-data-firebase
• Modelo de IA generativa que sabe mucho sobre como programar el ESP32 y su infinidad de librerías: https://chatgpt.com/

4. Esquemático del prototipo realizado

Finalmente, tendréis que realizar un esquemático con la herramienta Fritzing que tendréis que entregar en Moodle junto con el código del programa desarrollado. Para ello tendréis que importar los símbolos necesarios que se encuentran en Moodle si no lo habéis realizado con anterioridad.

5. Mejoras sobre el proyecto

Tenéis varias opciones de cara a mejorar el proyecto y el conocimiento adquirido mediante su desarrollo.

Por un lado, podéis investigar como se utiliza el sistema de control de versiones Git para guardar vuestros progresos durante el desarrollo.

Por otro lado, disponemos de más sensores, pantallas OLED donde mostrar información, tiras de led programables y material variado que podéis conectar a la placa y tratar de manejarlo. Todas ellas disponen de librerías de forma que su manejo es relativamente sencillo.

## Página 11

Conclusión

Con la realización de este proyecto hemos conseguido comunicarnos con la plataforma cloud Firebase de Google, tanto para enviar información como para recibirla desde nuestra placa de desarrollo con el procesador ESP32.

Es importante que tengáis cubierto el mínimo de esta práctica puesto que la emplearéis en el módulo de programación, realizando una aplicación Android que también se comunique con Firebase para interactuar con nuestro prototipo.

