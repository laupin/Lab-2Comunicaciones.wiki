LABORATORIO DE COMUNICACIONES 2

grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
Resumen - Para este informe, se realizó un programa donde se logró configurar la comunicación entre un Arduino Maestro y otro Arduino Esclavo mediante el protocolo de comunicación RS845, donde se interactúa con un motor dc y una resistencia tiza en serie, lo que se busca es reflejar el comportamiento de estos componentes por medio del ADC del Arduino Maestro, donde se logre graficar por medio de una interfaz su comportamiento todo esto por medio de Bluetooth, dando clic a la pantalla del computador y este fuera capaz de permitir la lectura continua del valor de la variable de acuerdo al botón seleccionado en conjunto el Arduino esclavo se 
 transmitan también los datos haciendo uso de la comunicación con el I2c ilustrando en el display la información. 

Palabras clave - Arduino, Comunicación, Bluetooth, maestro, esclavo, transmisión de datos, Portátil y procesamiento de información.

Abstract: For this report, a program was made where it was possible to configure the communication between an Arduino Master and another Arduino Slave through the RS845 communication protocol, where it interacts with a dc motor and a chalk resistor in series, what is sought is to reflect the behavior of these components through the ADC of the Arduino Master, where it is possible to plot through an interface their behavior all this through Bluetooth, clicking on the computer screen and this was able to allow the continuous reading of the value of the variable according to the selected button together the Arduino slave also transmit the data using a Bluetooth interface. 
 The data is also transmitted using the communication with the I2c illustrating the information on the display. 

Keywords - Arduino, Communication, Bluetooth, master, slave, data transmission, Portable and information processing.

*************************************************************************

INTRODUCCION: Se presentan en diversos protocolos de comunicación por ejemplo, existen muchos protocolos al establecer una conexión a internet y según el tipo que se necesita establecer, dichos protocolos van a variar. Además, la comunicación a internet no es el único tipo de comunicación cuando hablamos de transmisión de datos e intercambio de mensajes en redes. En todos los casos, los protocolos de red definen las características de la conexión. A diario usamos los diferentes tipos de protocolos de comunicación para la transmisión de datos, desde enviar un correo hasta escuchar música online.
********************************************************************************

Objetivos:
- Conocer el funcionamiento y aplicaciones de buses de campo
- Calcular pérdidas en diferentes medios de transmisión
- Diseñar protocolos de comunicación a nivel de campo

**********************************************************************************
MARCO TEORICO:
Para lograr entender el objetivo de esta practica debemos definir algunos conceptos antes de seguir con el cumplimiento de cada requisito propuesto por la guía:

RS485 es un estándar de comunicaciones muy utilizado en aplicaciones de adquisición y control de datos. Una de sus principales ventajas es que permite incluir varios dispositivos RS485 en el mismo bus, lo que hace posible que varios nodos se conecten entre sí.  

La conexión serie EIA-485 es realizada utilizando un cable de dos o tres hilos: un hilo de datos, un hilo con datos invertidos a menudo, un hilo cero (tierra, 0 V). De este modo, los transmisores y los receptores intercambian los datos a través de un cable de par trenzado de hilos rígidos de 22 o 24 AWG.
![image](https://user-images.githubusercontent.com/111610135/189241771-7bd705ed-6e41-428b-b6ed-b9eb9ccb1abb.png)

¿Hasta qué distancia se puede utilizar el RS485?

Las redes de comunicación construidas con la interfaz RS-485 se componen de transceptores conectados por un par trenzado (dos hilos trenzados). La principal función de la interfaz RS-485 es la transmisión de datos diferencial (equilibrada). Esto significa que la señal se transmite a través de dos hilos. Con ello, un hilo del par transmite la señal original y el otro su copia inversa.

¿Qué es el protocolo de comunicación RS485?

Cuando la línea de comunicación RS485 está preparada para funcionar a nivel físico, hay que pensar en el protocolo de transferencia de datos: es decir, es necesario que los dispositivos del sistema establezcan un formato común para la transmisión de los paquetes de datos.

Comunicación RS-485: 
principales características

A pesar de la gran variedad de soluciones alternativas que existen actualmente, la tecnología RS-485 sigue siendo la base de muchas redes de comunicación. Las principales ventajas de la interfaz RS-485 son:

+ intercambio de datos bidireccional a través de un par de hilos trenzados;
+admite varios transceptores conectados a la misma línea, es decir, permite crear una red;
+ gran longitud de la línea de comunicación;
+alta velocidad de transmisión.


Veamos ahora las principales características de la comunicación RS-485:

Transmisión de datos bidireccional semidúplex
El flujo de datos serie puede ser transportado en una única dirección, la transferencia de datos hacia el otro lado requiere la utilización de un transceptor. Un transceptor (comúnmente llamado 'controlador') es un dispositivo o un circuito eléctrico que forma una señal física en el lado del transmisor.

Canal de comunicación simétrico
La recepción o transmisión de datos exige dos hilos de señal equivalentes. Los hilos se utilizan para transmitir información en ambas direcciones (alternativamente). Gracias a un cable de par trenzado, el canal simétrico aumenta significativamente la estabilidad de la señal y elimina la radiación electromagnética generada por la señal útil.

Multipunto
La línea de comunicación RS-485 puede funcionar con varios receptores y transceptores conectados. Es decir, se puede conectar un transmisor y varios receptores simultáneamente a la línea de comunicación. Todos los otros transmisores que precisen conectarse deberán esperar hasta que la línea de comunicación esté disponible para la transmisión de datos.

RS485 vs RS232: Comparación de los protocolos de comunicación serie
Los protocolos de comunicación serie RS485 y RS232 se utilizan desde hace más de 50 años y siguen siendo muy utilizados en las empresas y la industria. La ampliación de las capacidades del estándar RS232 fue determinante para el desarrollo del protocolo RS485. La siguiente tabla ofrece una visión general de los dos estándares.

![image](https://user-images.githubusercontent.com/111610135/188233789-71a81b4b-2aff-4955-a8f7-6e140a5c1e9d.png)


Librería LiquidCrystal_I2C para Arduino
![image](https://user-images.githubusercontent.com/111610135/189432782-6c6126c0-9533-4e7a-b928-38832e393092.png)

Existen diferentes tipos y versiones de librerías para trabajar con el módulo Adaptador LCD a I2C, información más completa pueden encontrar en: se usara la librería [LiquidCrystal_I2C]

Las funciones que utiliza esta librería son similares a la librería LiquidCrystal de Arduino, revisaremos las funciones principales:

LiquidCrystal_I2C(lcd_Addr, lcd_cols, lcd_rows)
Función constructor, crea un objeto de la clase LiquidCrystal_I2C, con dirección, columnas y filas indicadas.

init()
Inicializa el modulo adaptador LCD a I2C, esta función internamente configura e inicializa el I2C y el LCD.

clear()
Borra la pantalla LCD y posiciona el cursor en la esquina superior izquierda (posición (0,0)).

setCursor(col, row)
Posiciona el cursor del LCD en la posición indicada por col y row(x,y); es decir, establecer la ubicación en la que se mostrará posteriormente texto escrito para la pantalla LCD.

print()
Escribe un texto o mensaje en el LCD, su uso es similar a un Serial.print

scrollDisplayLeft()
Se desplaza el contenido de la pantalla (texto y el cursor) un espacio hacia la izquierda.

scrollDisplayRight()
Se desplaza el contenido de la pantalla (texto y el cursor) un espacio a la derecha.

backlight();
Enciende la Luz del Fondo del LCD

noBacklight();
Apaga la Luz del Fondo del LCD

createChar (num, datos)
Crea un carácter personalizado para su uso en la pantalla LCD. Se admiten hasta ocho caracteres de 5x8 píxeles (numeradas del 0 al 7). Dónde: num es el número de carácter y datos es una matriz que contienen los pixeles del carácter. Se verá un ejemplo de esto más adelante.
********************************************************************************************
PROCEDIMIENTO:
- Realizar la conectividad de los dispositivos que se muestran en la figura con el propósito de poder comunicar cada uno de los terminales, utilizando los diferentes protocolos propuestos. En el computador, se de hacer una interfaz que muestre de manera numérica y gráfica, cada una de las variables que se encuentran conectados al respectivo esclavo. Para esto utilice el compilador Python.
- Se debe mostrar en el osciloscopio las tramas de los diferentes protocolos, si se hace en simulación.
- Para la práctica se deben utilizar máximo 2 sistemas embebidos.
- La práctica puede ser realizada a través de la simulación, utilizando herramientas como Proteus.
- Se debe hacer un análisis de las de señales y las tramas que se manejan en cada protocolo. Mostrando la distancia máxima que maneja cada protocolo.
- Los protocolos que no se puedan implementar en físico o en simulación, basta con hacer un análisis de su funcionamiento en el informe y sustentarlo el día de la entrega.
- Explicar con detalle el tipo de medio de comunicación que puede ser utilizado para cada uno de los protocolos.
- En la figura 1, se muestra una conexión general de los dispositivos, sin embargo, el grupo de trabajo, debe realizar una propuesta, para hacer
esto, utilizando solo un sistema embebido o un máximo de dos. Tenga en cuenta que un sistema embebido, tiene en su arquitectura, varios puertos
tipo UART, varios puertos tipo I2C, SPI y otros.
![image](https://user-images.githubusercontent.com/111610135/189240902-a743ce27-8e30-41cb-822d-d3f48fa58b36.png)


************************************************************************************************
DESARROLLO DE LA PRACTICA

En primer lugar se ilustro el siguiente esquema que representa un Arduino Maestro conectado al protocolo de comunicación RS485 y otro Arduino Esclavo.
Para ello, se utilizara el modulo Adc del Arduino Maestro para representar el comportamiento que tiene un motor dc y en seria una resistencia de tiza para poder ilustrar este comportamiento mediante una interfaz lograr ilustrar valores y graficas de la respuesta obtenida, todo esto por medio de Bluetooth y en el Caso del Arduino Esclavo se hará uso del I2c para mostrar los datos en una LCD.
   
![WhatsApp Image 2022-09-02 at 12 55 38](https://user-images.githubusercontent.com/111610135/188218041-26299696-52fe-4544-8803-eab7500328f9.jpeg)


Como se puede observar en la siguientes imágenes: los datos desde 3 v el motor se encuentra a 0.25 A, midiendo con la resistencia en serie tenemos 0.19 A y a la vez se calcula la tensión del sistema, manteniendo un valor de 0.19 A*2.2 Ω dando un resultado de 0.418 v.
![image](https://user-images.githubusercontent.com/111610135/189242033-ef8ae873-d238-4ed2-8dd4-b76316bab37e.png)

Luego de determinar los parámetros a los que se debe encontrar el motor y la resistencia, se inicia a hacer la programación del esquema mostrado anteriormente para la comunicación con el protocolo RS485 y los dos Arduinos. Para después ir a hacer las conexiones correctas para que el montaje funcione correctamente.  

************************************************************************************************
CONCLUSIONES:
- Nos dimos cuenta que el RS485 admite varios transceptores conectados a la misma linea, es decir, permite crear una red.
- Este protocolo de comunicacion permite el intercambio de datos bidireccional a traves de un par de hilos trenzados.
- Observamos que este protocolo maneja una gran longitud de linea de comunicacion y alta velocidad de transmision.
- Se logra implementar la comunicacion con el protocolo RS485 mediante el arduino y un modulo de bluetooth removiendo el motor dc y en serie a la resistencia, la parte del modulo bluetooth fue un gran reto, ya que se implemento una interfaz grafica en App Inventor conectando el Bluetooth en conjunto al reconocimiento con el programa de Arduino, de alli se identifica la programacion de bloques mediante la interfaz de app donde se envia un dato int y este se reconoce en el programa del servomotor cumpliendo con la lectura del valor entero y logrando la conversion de entero a grados donde se cumple mover el servomotor.

-




