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


