# Processor Expert
Para la parte de programación del microprocesador se utilizó el programa CodeWarrior, específicamente la parte de Processor Expert de éste. Se utilizaron los siguientes módulos:
* BitIO: En este módulo se adquirió la información de ambos sensores digitales.
* ADC: En este módulo, a través de la lectura del potenciómetro, se adquirió la información de cada eje del acelerómetro.
* TimertInt: La interrupción que es generada cada 0.5ms para enviar información de forma rápida al lenguaje de alto nivel.
* AsynchroSerial: Se utilizó para la comunicación serial con la parte de alto nivel (Software implementado en Processing).

# Protocolo de comunicación
Ya que la información suministrada por el ADC es de 12 bits, se necesita más de un byte para poder ésta ser enviada por puerto serialm por lo que se implementó este protocolo de comunicación, el cual separa los bits del ADC de la siguiente manera:

Sensores digitales 1 y 2                

` 1 0 `  

Valor del ADC de 12 bits                              
` 1 0 1 1 0 1 1 0 0 1 0 1 `


Byte 1  


` 0 1 0 1 0 1 1 0`  
                        
Byte 2


` 0 1 1 0 0 1 0 1 `

De esta forma, y estableciendo que los primeros bits de cada byte sean siempre 0, se utilizaron dos bits restantes del byte 1 para así colocar los bits de los sensores digitales.

Como contabamos con dos variables de 12 bits, necesitamos al menos dos canales para enviar la información yésta sea recibida de manera correcta. Tambíen se necesitó una cabecera para hacer saber al lenguaje de alto nivel cuando empezaba la transmisión de datos y así saber si se está sincronizado o no con al cabecera, esto se implementó en el alto nivel con al función "sincronize".

`void syncronize(){

  if(!sync){

    if(inBuffer[0] < 0){

      sync=true;


    }

  }

}'


De manera que, el protocolo tomó la siguiente forma

Cabecera

`0xFF`

Canal 1

`Byte1-Byte2`

Canal 2

`Byte1-Byte2`
 

Aquí se muestran los códigos utilizados en el CodeWarrior de bajo nivel los cuales fueron quemados en el microprocesador para así obtener su funcionamiento de comunicar los sensores con el lenguaje de alto nivel:

[CodeWarrior](https://github.com/chinch2/Proyectos-2/tree/master/CodeWarrior)

Aquí el diagrama de flujo que representa el comportamiento del código, en la explicación del protocolo se ilustró el ejemplo de 2 bytes, pero en este proyecto se implementó un byte por canal, se realizó la lectura de 2 pines del ADC (potenciómetro PTA0 y PTA1 como dos señales analógicas) y un pin digital (sensor infrarrojo) junto con un botón del micro para las dos señales digitales.


[[/Image/Diagramadeflujo.jpg]] 
