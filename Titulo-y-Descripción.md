# Implementación de Hardware y Software de un juego de tipo "Shooter" a través de el MC9S08QE128.

[[/Image/Introduccion1.jpeg|width=300px]] 

[[/Image/Introduccion2.jpeg|width=300px]]

[[/Image/Introduccion3.jpeg|width=300px]]

En este proyecto se busca implementar un juego de tipo Shooter a través de un canal de adquisición que consta de dos fuentes alimentadas de un adaptador inteligente conectado a 110 V de la toma de corriente. Estos dos canales de adquisición consta de un canal para los sensores analógicos, que en este caso se utilizó un acelerómetro de dos ejes, y otro para el sensor digital infrarrojo, estos sensores tienen dos salidas analógicas (una por cada eje del acelerómetro), una salida digital en el infrarrojo. Estas 3 salidas son llevadas al microprocesador y de esta manera éstos son adquiridos, se tiene otra salida más que es uno de los botones del microprocesador, el cual es el otro sensor digital, pero éste no necesita de un canal de adquisición ya que éste ya es adquirido por el microprocesador. Aquí podemos ver un diagrama del bloque donde se tiene todo lo principal de este proyecto.

[[/Image/DiagramaDeBloque.jpg]]






