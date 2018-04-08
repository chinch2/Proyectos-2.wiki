Para poder introducir datos por serial al software es necesario primero condicionar los sensores para éstos poder suministrar los datos, protegiendo el DEMOQE de algún sobre voltaje, para esto se conectaron dos fuentes de alimentación básicas, de manera que a la entrada de los pines de conexión del micro no se tengan más de 3V, alimentando los sensores pero regulando su voltaje de salida de datos a un voltaje menor igual a 3V, voltaje máximo que se le puede pasar al DEMOQE.

Para este proyecto se utilizaron dos fuentes reguladas, las cuales están protegidas por un diodo schottky, una de éstas regula 5 voltios y es usada para las alimentaciones de los canales de adquisición, la otra fuente regula 3 voltios y ésta alimenta uno de los sensores, en este caso el acelerómetro.
# Componentes
## * Diodo Schottky
El diodo Schottky 1N5819 nos permite proteger la entrada de los reguladores en caso de aplicar un voltaje inverso, de esta manera podemos estar seguros que en caso de un descuido dañemos los equipos del laboratorio, y además nos permite asegurarnos que la corriente máxima sea de 1 A, evitándonos así excesos de potencia.
## * Fuente regulada de 5 Voltios
Para esta fuente usamos el circuito integrado LM2940-5, con el tupo de encapsulado que se puede ver en la figura 


![](http://www.piclist.com/images/www/hobby_elec/gif/pic6_a352_2.gif)

Es un regulador de la familia LM2940-N de Texas Instruments, puede generar una salida de hasta 1 A con una caída de 0.5V. Para el modelo de LM2940-5, tenemos una salida fija de 5 V.
Aquí podemos observar el diagrama del montaje para cualquiera de los chips de la familia LM2940, se utilizan condensadores de 10 uF y para obtener el otro valor utilizamos dos condensadores en paralelo en vez de uno solo: uno electrolítico y otro cerámico, de esta manera podemos tener una mejor señal de salida.

![](https://moderndevice.com/wp-content/uploads/images/products/lm2.jpg)

## Fuente regulada de 3 Voltios
Para la conexión y posterior uso de esta fuente usamos el circuito integrado LM317. El circuito integrado LM317 funciona como un regulador de voltaje estricto positivo que puede ajustarse. El chip, fabricado por Texas Instruments, tiene la capacidad de suministrar 1.5 A en un rango 1.25 V a 37 V, cuenta con una regulación de línea de 0.01% y de carga de 0.1%, tenemos un limitador de corriente, y protección de recalentamiento térmico.

en las siguientes figuras observamos el circuito que se conectó utilizando el integrado y la configuración de pines del mismo. Se utilizaron condensadores y resistencias de valores C1 = 10 uF C2= 10 uF R1 = 350 Ohm R2 = 240 Ohm.

![](https://www.robomart.com/image/catalog/RM0057/01.png)

# Montaje del Circuito




