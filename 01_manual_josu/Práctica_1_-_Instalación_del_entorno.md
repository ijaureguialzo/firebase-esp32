# Práctica 1 - Instalación del entorno

## Página 1

Práctica 1: Instalación del entorno
Industria 4.0: IoT

Josu López Fernández
Licencia CC BY-SA 4.0

Egibide

Curso 2024-2025

## Página 2

Índice

Introducción ..................................................... 2
    Objetivos ..................................................... 2
    Material necesario ........................................... 2

Desarrollo de la práctica ........................................ 3
    1. Instalación del driver CP210x para la comunicación con el ESP32 .......... 3
    2. Instalación de Visual Studio Code .......................... 4
    3. Instalación de PlatformIO en Visual Studio Code ............ 5
    4. Instalación de Fritzing .................................... 6

Conclusión ..................................................... 7

## Página 3

Introducción

En esta práctica vamos a instalar todo el software necesario para poder programar los ESP32, además de instalar una herramienta para poder realizar esquemáticos sencillos.

Objetivos

• Aprender a instalar y configurar las herramientas necesarias para programar la placa ESP32, incluyendo los drivers de comunicación, el IDE Visual Studio Code y PlatformIO.
• Aprender a instalar y configurar una herramienta para poder realizar esquemáticos sencillos como es Fritzing.

Material necesario

• Ordenador con Windows (también se puede con Linux o Mac aunque no está recogido en esta guía).
• Conexión a internet.
• Placa ESP32 y cable microUSB.
• Todo el software se encuentra tanto en las propias páginas de los fabricantes como en el curso de Moodle.

## Página 4

Desarrollo de la práctica

1. Instalación del driver CP210x para la comunicación con el ESP32

Para que nuestro ordenador se pueda comunicar con la placa ESP32 necesitamos instalar los drivers correspondientes. Las diferentes placas de desarrollo disponibles en el mercado pueden disponer de diferentes chips de comunicación, siendo los más comunes el CP210x de Silicon Labs, el CH340 de WCH, el FT232 de FTDI o el PL2303 de Prolific.

El propósito de estos chips de comunicación es la conversión de USB a UART y sirve tanto para grabar el software en la placa de desarrollo como para posteriormente durante la ejecución del software poder intercambiar información entre la placa de desarrollo y el PC tal y como veremos más adelante.

El chip de comunicación en nuestras placas es el CP210x de Silicon Labs (se puede ver en la propia serigrafía del chip), por lo que procederemos a descargar el driver de la siguiente dirección: https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers.

Una vez en la página, hemos de ir a la sección Downloads y descargar el archivo CP210x Windows Drivers.zip. Lo descomprimimos y a continuación ejecutamos el instalador CP210xVCPInstaller_x64.exe, siguiendo el proceso habitual de instalación.

Para verificar que la instalación ha sido correcta, conectaremos el la placa de desarrollo mediante el cables microUSB al PC y comprobaremos que se enciende el LED rojo de la parte inferior izquierda. A continuación, ejecutaremos el Administrador de dispositivos (click de recho sobre el botón de inicio -> Administrador de dispositivos) y comprobaremos bajo la

## Página 5

sección Puertos COM que nos aparece correctamente identificado el puerto de comunicaciones tal y como se ve a continuación:

Puertos (COM y LPT)
  Puerto de comunicaciones (COM1)
  Silicon Labs CP210x USB to UART Bridge (COM3)

En caso de que nos aparezca con otro nombre y/o con un triángulo de advertencia amarillo algo ha ido mal en el proceso.

2. Instalación de Visual Studio Code

Para programar la placa de desarrollo utilizaremos el IDE (Integrated Development Studio) Visual Studio Code de la compañía Microsoft.

VSCode es una aplicación gratuita que podemos emplear para programar en infinidad de lenguajes de programación y plataformas. En nuestro caso la instalaremos dado que PlatformIO se integra perfectamente dentro de VSCode tal y como veremos más adelante.

Nos dirigiremos a https://code.visualstudio.com/, accederemos a la sección Download y escogeremos la plataforma Windows. En caso de utilizar otro sistema operativo VSCode también dispone de instaladores tanto para Mac como para Linux.

Una vez descargado el instalador, lo ejecutaremos y seguiremos los pasos habituales en una instalación de este tipo sin cambiar ninguna de las opciones que nos muestra.

Al finalizar la instalación ejecutaremos VSCode desde el menú de inicio para comprobar que la instalación ha sido correcta.

## Página 6

Finalmente haremos click en la opción Mark Done para cerrar el asistente de configuración.

3. Instalación de PlatformIO en Visual Studio Code

PlatformIO (https://platformio.org/) es un plugin que se integra en el entorno de desarrollo Visual Studio Code para poder trabajar con infinidad de familias de microcontroladores entre las que se encuentran los ESP32.

Para instalar PlatformIO lo haremos directamente desde el propio VSCode siguiendo estos pasos:

1. Abre Visual Studio Code.
2. Ve al menú de Extensiones (icono de cuadrados en la barra lateral izquierda).
3. En la barra de búsqueda de extensiones, escribe PlatformIO.
4. Selecciona la extensión PlatformIO IDE y haz click en Instalar. Confirma que confías en el desarrollador.
5. Una vez instalado, te pedirá a través de la consola de la parte inferior que reinicies Visual Studio Code. Por lo tanto, ciérralo y vuelve a abrirlo.
6. A continuación aparecerá una ventana similar a la de la sección anterior titulada Get

## Página 7

started with PlatformIO IDE. Es importante que pulses el botón Install PlatformIO Core.
7. Una vez instalado, pulsa sobre Mark Done para cerrar el asistente de configuración.

A continuación veremos que en la parte izquierda de VSCode nos aparece el logotipo de PlatformIO. La mayoría de operaciones las realizaremos a través de PIO Home, el menú desde donde crearemos los proyectos, importaremos las librerías, etc.

Para acceder a dicho menú tenemos dos opciones: o bien desde dicho icono -> Quick Access -> PIO Home -> Open, o desde el icono de la casita que se encuentra en la parte inferior izquierda de la ventana.

![Captura de pantalla de VSCode con el menú PIO Home resaltado](page_320_624_1047_482.png)

En la siguiente práctica veremos como se crean y ejecutan los proyectos.

4. Instalación de Fritzing

Fritzing (https://fritzing.org/) es una herramienta open source para el diseño electrónico muy ligado al mundo Arduino. Con esta herramienta podremos documentar nuestros prototipos, compartirlos con otras personas, crear PCBs para producción, etc.

Podemos descargar la herramienta para Windows directamente desde el siguiente enlace:

## Página 8

https://fritzing.org/release_downloads/351 y ejecutar el instalador con el habitual proceso de instalación.

Una vez instalada en el sistema, podemos ejecutar sin problema la aplicación.

![Captura de pantalla de la interfaz de Fritzing con proyectos y componentes](page_246_370_1097_482.png)

Conclusión

Ya tenemos instaladas todas las aplicaciones necesarias:

• Mediante el driver de comunicación podremos tanto programar la placa como comunicarnos con ella durante su ejecución.
• Mediante Visual Studio Code y PlatformIO podremos crear proyectos, compilarlos, enviarlos a la placa y conectarnos por terminal.
• Mediante Fritzing podremos documentar los esquemáticos de nuestros prototipos.

