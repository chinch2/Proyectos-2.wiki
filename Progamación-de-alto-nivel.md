# Esquema general

![](http://wikitronica.labc.usb.ve/images/thumb/5/54/DEMOQE128%2BMC9S08QE128.png/300px-DEMOQE128%2BMC9S08QE128.png  )


A través de comunicación serial se pasaron los datos desde el DEMOQE a la PC.

![](https://http2.mlstatic.com/D_Q_NP_179911-MLV20660447110_042016-Q.jpg)

![](https://processingfoundation.org/content/1-home/processing-social.jpg)

Una vez en la PC utilizando el compilador de Processing en lenguaje de Java, se implementó un código, el cual puede acceder aquí:
[Proyecto Shooter](https://github.com/chinch2/Proyectos-2/blob/master/ProyectoShooter/ProyectoShooter/ProyectoShooter.pde)

## Processing
Es un programa que permite realizar sketchs a través de código de alto nivel en Java.

### Módulos del código
* Setup

Dentro de este módulo hacemos la construcción de la ventana del código, colocando un tamaño de 800x500 píxeles, un Framerate de 800, así como la inicialización de un puerto serial, donde se guardarán los valores de los canales analógico y digital obtenidos del micro, de esta manera tenemos 4 variables (val1, val2, sensores analógicos, ambos ejes del acelerómetro, y dig1, dig2, que son los dos sensores digitales, el infrarrojo y el  botón PTA del micro) las cuales van a utilizarse como referencias para la implementación del juego.
* Draw

En este módulo se hace el dibujo de todo el juego, aquí, y en el código anexo se puede observar la utilización de clases y de variables locales y globales. Básicamente se basa en targets, bottles, una mira y un escudo:

1. Targets: es una clase la cual cuenta con circunferencias con un radio y ubicación a gusto del usuario definidas y declaradas al principio del código, las cuales cuentan con una función de ataque, si el target ataca afectará al usuario, ya sea bajándole puntos de vida (HP) o puntos de escudo (SP), si se dispara a una target con la mira ésta desaparecerá y aparecerá en otro lugar al azar de la pantalla, al matar 3 veces a la misma target ésta desaparecerá, al desaparecer las 3 targets antes de que éstas acaben con los puntos de vida y de escudo, el usuario ganará el juego.

2. Bottles: es una clase que se basa en rectángulos que tienen la función de restaurar ó sumar puntos de vida o escudo, una vez se dispara a una de éstas, desaparecerá y aparecerá en otro lugar al azar de la pantalla, igual que los targets. Al acertar 2 veces cada tipo de bottle, éstas desaparecerán, dándole al usuario la capacidad de "curarse", pero sólo en dos oportunidades.

3. Mira: La mira es la implementación central de este proyecto, ya que para esta se utilizaron los dos ejes del acelerómetro, de manera que el usuario tiene la capacidad de controlar la mira con la inclinación y declinación del acelerómetro. Para esto se utilizó la lógica de las gravedades. Dependiendo de lo inclinado que esté el acelerómetro, éste pasará por datos serial un valor mayor o menor y en base a ésto, mapeado correctamente en la pantalla, se moverá la mira al gusto del usuario. Esta mira tiene la capacidad de disparar, utilizando el botón PTA del micro.

Para colaborar con la sensibilidad del movimiento de la mira y debido a que los valores recibidos del acelerómetro son un poco inestables, se implementó una especie de filtro digital, el cual va a sumar 25 valores consecutivos leídos por puerto serial de los canales del acelerómetro y luego dividir el resultado entre 25, de esta manera si se recibe algún pico de valor, éste se verá filtrado y de esta manera se logra mantener un poco más estable el movimiento de la mira.

`
if (val1Buffer.size() != 0 && val2Buffer.size() != 0) {
       
        j++;

        aux1=val1Buffer.get(0);

        aux2=val2Buffer.get(0);

        xp = xp + aux1;

        yp = yp + aux2;

        val1Buffer.remove(0);

        val2Buffer.remove(0);

      if (j == 25){

      xp1 = xp/25;

      yp1 = yp/25;
      xl = map(xp1, 3, 24, 0, width);//770 2300

      yl = map(yp1, 900, 2611, height, 0);`

4. Escudo: Para tener protección contra el ataque de los targets, se implementó un escudo que va a recibir el disparo de los targets en caso de ser activado, éste se activará activando el sensor infrarrojo que se está en el protoboard, al acercar a 1mm aprox. una superficie preferiblemente blanca, el sensor digital, a través del micro, cambiará y subirá la bandera del mismo en el código, activando el escudo, sin embargo, tanto el escudo como la vida tienen 5 puntos cada uno, al perder todos los puntos de escudo por cada disparo recibido, no se podrá cubrir con el escudo y los disparos recibidos serán pérdida de puntos directamente. 

*   SerialEvent: Este módulo se utilizó para poder establecer comunicación entre el Hardware (sensores, Microprocesador, CodeWarraior, etc) con el lenguaje de alto nivel. Para esto se utilizó la librería de Puerto serial de Processing.
`import processing.serial.*; `

A continuación se presenta el diagrama de flujo donde se explica de manera resumida el comportamiento global del código, a través de los módulos explicados anteriormente:

[[/Image/diagramadejuego.png]] 
