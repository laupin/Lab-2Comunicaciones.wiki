LABORATORIO DE COMUNICACIONES 2

grupo

Edgar Delgadillo, Laura Pineda, Juan Vargas, Sebastián Pérez.

******************************************************************************************
El siguiente esquema representa un Arduino Maestro que muestre la respuesta de la resistencia por medio del Adc del Arduino donde se comunique por bluetooth y mediante de una interfaz grafica se refleje el comportamiento de la resistencia shunt, a la vez se comunicará con otro Arduino esclavo mediante el protocolo de RS485, en el Arduino Uno esclavo se mantendrá una comunicación con el I2c que también reflejara el comportamiento de los datos en la Display. 
   

![WhatsApp Image 2022-09-02 at 12 55 38](https://user-images.githubusercontent.com/111610135/188218041-26299696-52fe-4544-8803-eab7500328f9.jpeg)

.
Como se puede observar en la siguientes imágenes los siguientes datos desde 3v el motor se encuentra a 0.25mA, midiendo con la resistencia en serie tenemos 0.19mA y a la vez se calcula la tensión del sistema, manteniendo un valor de 0.19mA*2.2Ohm dando un resultado de 0.418V


Conceptos

RS485 es un estándar de comunicaciones muy utilizado en aplicaciones de adquisición y control de datos. Una de sus principales ventajas es que permite incluir varios dispositivos RS485 en el mismo bus, lo que hace posible que varios nodos se conecten entre sí.  

La conexión serie EIA-485 es realizada utilizando un cable de dos o tres hilos: un hilo de datos, un hilo con datos invertidos a menudo, un hilo cero (tierra, 0 V). De este modo, los transmisores y los receptores intercambian los datos a través de un cable de par trenzado de hilos rígidos de 22 o 24 AWG.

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






