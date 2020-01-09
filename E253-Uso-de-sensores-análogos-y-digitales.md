Realizado en con Felipe Lozano como colaborador ([cuenta github](https://github.com/Felipe-lozano-Steinmetz))

[Informe en repositorio de colaborador](https://github.com/Felipe-lozano-Steinmetz/Felipe-Lozano/wiki/E253-Uso-de-sensores-an%C3%A1logos-y-digitales)
# Resumen
En el presente informe se describirá el uso de un sensor ultrasónico como activador y desactivador de un actuador, en este caso un motor de corriente continua conectado a un led para indicar su funcionamiento, de modo que se logre su funcionamiento desde la programación hasta la conversión necesaria para darle sentido a la información recibida.

# Objetivos 

## Objetivo general

Familiarizar a los alumnos con el funcionamiento interno de  actuadores y sensores con los carácter análogos y digitales, lograr su funcionamiento y darle un uso aplicado en conjunto a los sensores y acatuadores disponibles.

## Objetivos específicos
* Poner en marcha un actuador mediante conexiones directas a la placa arduino y protoboard.
* Encontrar el sistema de conexión a la placa de arduino del sensor correspondiente.
* Programar el código necesario para la interpretación correcta de la información captada por el sensor.
* Encontrar un uso conjunto para los dispositivos utilizados.

# Sensores y Actuadores
El objetivo principal de la programación a través de arduino es ayudar en la automatización de un proceso, este proceso puede ser de carácter digital o físico, de los cuales nos centraremos en el último. En palabras simples, dichos procesos tienen la cualidad de requerir usualmente de un actuador o un dispositivo que realice una acción una vez que se le da la orden, y dicha orden puede ser emitida a través de un procedimiento interno del computador (también puede ser PLC, arduino, etc.) o también puede ser emitida a través de una señal de entrada, y dicha señal de entrada puede entenderse como un pulsador o botón, o una señal emitida por un sensor, un sensor que capta información la envía a un convertidos análogo-digital, y dicha información es interpretada por un computador para dar la orden correspondiente.
En síntesis, un actuador es un dispositivo que efectúa una orden, y un sensor un dispositivo que captura información.

De los dispositivos disponibles, los utilizados para llevar a cabo la experiencia, son los siguientes:
## LED
Corresponde a un diodo, un semiconductor unidireccional que cuando es atravesado por una corriente eléctrica en un sentido (de positivo a negativo) emite una luz.
## Sensor ultrasónico HC-SR04
Corresponde a un sensor que emite una señal sónica inaudible, que entrega como información el tiempo que transcurre entre el tiempo de ida de la señal, y el tiempo de regreso, de modo que dentro del rango de operación del sensor, puede utilizarse para determinar la posición de un objeto en función utilizando como datos la velocidad del sonido en las condiciones del ensayo, y el intervalo de tiempo.

Este sensor tiene un rango de sensibilidad cercana a los 3 [mm] que puede variar de acuerdo a la calidad entregada por el fabricante, y funciona en un rango cónico que se abre en 15° y de 2 hasta 400 [cm] de distancia máxima desde el sensor. Funciona con una corriente de 15 [mA] y 5 [Vcc].
## Motor de corriente continua 
Corresponde a un motor rotatorio pequeño que funciona a 5 [Vcc] con sentido de rotación invertible a través de la reversión de la polaridad entre los contactos que lo conectan a la fuente de poder correspondiente.

# Circuito a construir
El circuito a ensamblar corresponde a un conjunto que opere a un actuador a través de un sensor como mínimo, para el caso en particular, corresponde a un sensor de posición que a medida que se le acerca un objeto interrumpe la señal eléctrica, que se utilizará junto a un LED para hacer un símil de un conjunto de funcionamiento de un motor, en el cual si algo o alguien se aproxima más de un límite específico al motor este se detiene, el LED actúa como un indicador de que el sistema está en funcionamiento, y el pulsador como un paro de emergencia temporal, debido a que se encuentra en posición de interrumpir el circuito completo del actuador.


![Diagrama del conjunto sensor-motor con LED y pulsador](https://scontent.flim5-4.fna.fbcdn.net/v/t1.15752-9/73475217_835788556824576_7455355831857446912_n.png?_nc_cat=106&_nc_oc=AQmSnpCQmwzuYcnNKLmZhIBJfxprb_8ucxPIC2XhA4y6IP8c80EQEALacnWv4O1kmos&_nc_ht=scontent.flim5-4.fna&oh=98e8443f4ec850807d1df83a021dea15&oe=5E5E1A70)

_Diagrama del conjunto motor-sensor con LED y pulsador._
# Código para el funcionamiento del circuito
El código en cuestión para el sensor cuenta con la identificación de las entradas y salidas de las señales de sonido emitidas por el mismo sensor, pero la real dificultad al momento de escribir el código para el uso del sensor, es que requiere de una reinterpretación de la información entregada por el sensor, de modo que pueda dársele sentido a la información desplegada en patalla. 

Ésta reinterpretación consiste en la conversión del tiempo entre intervalos de medición a distancia de recorrida por la señal; esta señal se interpreta a través del cálculo de velocidad media, que consiste en una distancia recorrida dividida por el tiempo que tarda en recorrerse, para hacer uso de la fórmula hay que considerar la velocidad del sonido como un aproximado de 340 [m/s] y una consideración para darle sentido físico a la información, es que el tiempo entre intervalos es el tiempo que tarda la señal en realizar una ida y una vuelta, de modo que en teoría recorre dos veces la distancia desde el sensor hasta la posición de modo que en la ecuación debe ser dividida a la mitad.

Ya que el sensor hc-sr04 realiza una lectura cada 1,47 mili segundos, si se aplica la igual de velocidad del sonido correspondiente, se tiene que distancia = 340 x 1,47 = 341 milímetros, distancia que sería recorrida de ida y vuelta, por lo que la distancia real al objeto sera la mitad que corresponde a un valor final de 170 milímetros, factor que se utiliza para determinar la posición a través de las mediciones.
<pre><code>long dis;
long tiem;
int led1 = 11;
void setup( ){
Serial.begin(9600);
pinMode(10, OUTPUT); //salida del pulso generado por el sensor ultrasónico
pinMode(9, INPUT);//entrada del pulso generado por el sensor ultrasónico
pinMode(11, INPUT);//alarma de la distancia(encenderá el led)
}
void loop(){
digitalWrite(10,LOW);//recibimiento del pulso.
delayMicroseconds(5);
digitalWrite(10, HIGH);//envió del pulso.
delayMicroseconds(10);
tiem=pulseIn(9, HIGH);//fórmula para medir el pulso entrante.
dis= long(0.017*tiem);//fórmula para calcular la distancia del sensor ultrasónico.
if(dis>10){ //comparativo para la alarma se ingresa la distancia en la que encenderá o apagara.
digitalWrite(11, HIGH);
}
else
{
digitalWrite(11,LOW);
}
Serial.println("LA DISTANCIA MEDIDA ES:");
Serial.println(dis);
Serial.println("cm");
delay(500);
}</code></pre>

[Código del sensor de posición en repositorio.](https://github.com/renenilo1/probable-chainsaw/blob/master/sensorUltrasonicoHC-SR04.ino)

# Dificultades y eventualidades 
La dificultad principal debido a la naturaleza del circuito es el ajuste del voltaje de alimentación al circuito, ya que al considerarse la alimentación del sensor y el motor al mismo tiempo, la diferencia de voltaje generada es muy pequeña como para poner en marcha el motor, y gracias al LED instalado en el circuito es que se puede apreciar que efectivamente la diferencia de voltaje es mínima, ya que emite una luz tenue casi imperceptible bajo la iluminación de una habitación. Otro factor sigue siendo el no tener dominio pleno del lenguaje de programación C++, lo que limita el uso de los dispositivos lo que pueda ser encontrado en repositorios de dominio público.
# Conclusiones
Debido al tipo de comunidad en que se desarrolla el lenguaje de arduino el uso de los dispositivos que requieren de un código en específico se hace un procesos sencillo al poder encontrarse en una amplia mayoría de los casos el código que se está buscando, y no sólo eso, sino que también se puede encontrar adjunta una explicación paso a paso del código junto con un diagrama de como montar el dispositivo en cuestión, de modo que lo que realmente limita el uso de arduino es la capacidad de búsqueda del usuario y su habilidad para identificar cual de todos los códigos presentes son los que se adecúan al caso que se va a implementar.