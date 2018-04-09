
***

# Acondicionamiento
Para poder adquirir los datos por puerto serial, fue necesario acondicionar la señal de los sensores para que éstos suministraran la data de forma adecuada al ADC del micro, protegiendo a su vez el DEMOQE de algún sobre-voltaje. Para esto se diseñaron un par de canales de acondicionamiento analógico y uno digital, encargados de que a la entrada de los pines de conexión del micro no se tuvieran más de 3V, provenientes de la señal de los sensores. A continuación se muestra el esquemático a implementar en el protoboard, junto con el montaje pertinente realizado:

A continuación se citaran los componentes usados para la construcción de dichos canales de acondicionamiento:

[[/Image/montajecircuito.jpeg]]
[[/Image/montajeadquisicion.jpeg]]

***

A continuación mostraremos los bocetos realizados en la bitácora de los montajes realizados en el circuito mostrado arriba.
Para la adquisición de los sensores Analógicos:

[[/Image/bitacora2sensoresanalogicos.jpeg]]

Para la adquisición de los sensores Digitales:

[[/Image/bitacora1sensoresdigitales.jpeg]]


# Fuentes 
Para la alimentación de los canales de acondicionamiento (así como para la alimentación de los sensores), se utilizaron dos fuentes reguladoras de voltaje DC-DC, las cuales son aliementadas directamente de un equipo pre-regulador que se conecta a la linea central (110V), y que a su vez están protegidas por un diodo schottky. Las fuentes usadas fueron las siguientes: 

1. Una fuente que entrega 5 voltios, usada para las alimentación del LM324(Canales analógicos), del 74LS04(Canal digital) y del sensor TCRT1000 (FotoEmisor - FotoTransistor).
 
2. Una fuente que entrega 3 voltios usada para alimentar al sensor MMA6261Q (Acelerometro).

A continuación se citaran los componentes usados para la construcción de dichas fuentes:

***

## *Diodo Schottky 1N5819
El diodo Schottky 1N5819 nos permite proteger la entrada de las fuentes en caso de aplicar un voltaje inverso, de esta manera podemos estar seguros que en caso de un descuido se dañen los equipos del laboratorio, y además permite asegurar que la corriente máxima sea de 1 A, evitándonos así excesos de potencia.

***

## *LM2940-5
Para esta la fuente de 5V se uso el circuito integrado LM2940-5, con el siguiente tipo de encapsulado: 


![](http://www.piclist.com/images/www/hobby_elec/gif/pic6_a352_2.gif)

Este regulador de la familia LM2940-N de Texas Instruments, puede generar una salida de hasta 1 A con una caída de 0.5V. Para el modelo de LM2940-5, tenemos una salida fija de 5 V.
Aquí podemos observar el diagrama del montaje para cualquiera de los chips de la familia LM2940, se utilizan condensadores de 10 uF y para obtener el otro valor utilizamos dos condensadores en paralelo, uno electrolítico y otro cerámico, de esta manera podemos reducir enormemente el Ripple de salida a un menor costo y asi, tener una mejor señal de salida.

![](https://moderndevice.com/wp-content/uploads/images/products/lm2.jpg)

***

## *LM317
Para la conexión y posterior uso de la fuente de 3V usamos el circuito integrado LM317. El circuito integrado LM317 funciona como un regulador de voltaje estricto positivo que puede ajustarse. El chip, fabricado por Texas Instruments, tiene la capacidad de suministrar 1.5 A en un rango 1.25 V a 37 V, cuenta con una regulación de línea de 0.01% y de carga de 0.1%, tenemos un limitador de corriente, y protección de recalentamiento térmico.

En las siguintes figuras observamos el circuito que se conectó utilizando el integrado y la configuración de pines del mismo. Se utilizaron condensadores y resistencias de valores C1 = 10 uF C2= 10 uF R1 = 350 Ohm R2 = 240 Ohm.

![](https://www.robomart.com/image/catalog/RM0057/01.png)

Boceto de la bitácora para el circuito de las fuentes de 5 V y 3 v:

[[/Image/bitacora3fuentes.jpeg]]


***

A continuación se muestra el esquemático a implementar en el protoboard, junto con el montaje pertinente realizado:

[[/Image/montajefuentes.jpeg]]
