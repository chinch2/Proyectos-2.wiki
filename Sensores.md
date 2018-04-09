# Acelerómetro de 2 ejes (MMA6200Q SERIES EVAL BOARD)

[[/Image/acelerometro.jpeg|width=350px]]

Boceto de la Bitácora para los pines del Acelerómetro:

[[/Image/bitacora4acelerometro.jpeg]]


Este sensor es un acelerómetro cuyos datos son obtenidos mediante puerto serial a través del potenciómetro sirviendo de ADC. Se utilizaron los dos ejes y, a través de la medida de gravedades dependiendo del grado de inclinación del sensor, éste pasará dos datos mediante puerto serial a la capa de alto nivel que, dependiendo de como se incline el sensor, éste será mayor o menor. Para la utilización de este sensor se conectaron los 4 pines, los dos de los dos canales, el de la tierra y el del VCC, el cual es de 3V, y de esta manera, condicionando las señales que salen de ambos ejes, se pasaron por puerto serial al código de processing. 

***

En nuetro proyecto, este sensor se colocó encima de un guante, de manera que con la inclinación de la mano se mueva a gusto la mira del juego para disparar a los objetivos.

Datasheet del sensor:

[MMA6200Q Series XY-Axis Low g Acceleration Sensors](http://www.kosmodrom.com.ua/data/uskorenie/MMA6200QFS.pdf)

# Sensor Infrarrojo 

[[/Image/fotosensor1.jpeg]|width=350px]]
[[/Image/fotosensor2.jpeg|width=350px]]

Boceto de la Bitácora para los pinens y el modelo circuital del Fotosensor:

[[/Image/bitacora5fotosensor.jpeg]]


# Botón del Microprocesador MC9S08QE128

![](http://wikitronica.labc.usb.ve/images/thumb/5/54/DEMOQE128%2BMC9S08QE128.png/300px-DEMOQE128%2BMC9S08QE128.png)

