# Resumen
En la siguiente página se presentarán como objetivo principal los códigos para un software arduino para lograr el comando "blink" o parpadeo de un LED dentro de un bucle de repetición del código, siendo estos bucles de tipo "while" y "for". También se presentarán las soluciones a eventualidades particulares encontradas durante el desarrollo de la experiencia.
# Objetivos
## General
Lograr un primer acercamiento al alumno a la tecnología de software y hardware arduino, a sus componentes básicos, y elementos que permiten un funcionamiento básico del conjunto.
## Específico
* Que el alumno escriba un código de arduino para el comando 'blink'.
* Que el alumno escriba un código de arduino con el comando 'blink' dentro de los bucles 'while' y 'for'.
# Cómo funciona un LED
## Diodos
Se le llama a un dispositivo de dos terminales que permite la circulación de la corriente eléctrica en un solo sentido, y bloqueando el paso si circula en el sentido contrario, esto logra que se pueda dar su funcionamiento como polarizadores de sus correspondientes salidas, sea como directa (a favor de la corriente) e indirecta (en contra de la corriente). Otro uso de los mismo es que tienen una función cómo rectificadores al transformar la corriente que circula a través de ellos de alterna a continua.
> Un diodo es un dispositivo semiconductor que actúa esencialmente como un interruptor unidireccional para la corriente. Permite que la corriente fluya en una dirección, pero no permite a la corriente fluir en la dirección opuesta. (1)
## LED's
Llamados así por la sigla de su nombre en inglés _light emitting diode_, y cómo el mismo lo indica son diodos que actúan como resistencias semi-conductoras que emiten luz al ser atravesadas por una corriente. En general el voltaje promedio de un LED común oscila entre los 1.7 y 3.3 [Volts] a una corriente recomendada de 10 [mA] lo que implica por cálculo simple de potencia eléctrica (producto entre corriente y voltaje) un potencia que oscila desde los 17 a 33 [mW].

![Diagrama de un LED.](https://i.pinimg.com/originals/11/bc/ed/11bced2c812eed180da3dc6fa7974ef9.png)

# Objetivo de los códigos
Para este caso se trabajarán con una orden básica de arduino llamado blink, que consiste en energizar una salida de las disponibles en la placa de arduino por un tiempo determinado y luego desenergizarla por un tiempo determinado, al ser común esta orden con el trabajo en led's y el efecto es encender y apagar una luz, se le llama blink o parpadeo.

El circuito para el que se trabajarán dichos códigos, es el presentado en la siguiente figura. Donde la fuente electro magnética es suplida por la placa de arduino en su polo positivo y el negativo a través del contacto a tierra (GND) de la misma, el diodo presente es el LED correspondiente, y la resistencia en el circuito está dispuesta para no provocar un exceso de corriente sobre el LED, y que este no se rompa.

![Diagrama del circuito a construir en la experiencia.](https://upload.wikimedia.org/wikipedia/commons/thumb/7/76/Circuito_LED.svg/200px-Circuito_LED.svg.png)
## Código Blink y Loop
La función de un código blink, es entregar y quitar energía a un puerto una sola vez, para poder determinar o apreciar efectivamente el efecto del blink o de cualquier código en general es que se le da la orden de repetirse indefinidamente, es decir un bucle, dicho bucle es llamado en el lenguaje de arduino por la palabra bucle en inglés "loop"; de modo que al darle la orden del blink al arduino bajo el comando loop, lo que se logra es que el parpadeo se repita hasta que se le de una orden distinta al arduino o que en su defecto se le acabe la energía a la placa.

En el párrafo siguiente se ilustra un ejemplo de como se trabajaría la situación antes descrita, donde en el primer bloque del código se definen las variables de salida para que la placa de arduino pueda identificar las salidas a utilizar, y en el segundo bloque se hace mención de la función loop, se hace uso de os comandos "digitalWrite" que son para sobreescribir la información en el momento, es decir le está forzando a cambiar el estado de la señal de salida, las palabras "HIGH" y "LOW" son llamadas palabras reservadas, que dan la orden de energizar hasta el máximo valor posible, y hasta el mínimo posible respectivamente; finalmente el comando "delay" se utiliza para mantener un estado de la señal por un tiempo determinado, en el paréntesis se indica la cantidad de milisegundos que se atrasará la siguiente orden, de no estar este delay, el tiempo entre ordenes será el mínimo posible, que es de un milisegundo.
<pre><code>int led=13;
void setup() {
  // Definición de variables de salida
  pinMode(led,OUTPUT);
}
void loop() {
  // Código a por ser insertado en el bucle
  digitalWrite(led, HIGH);
  delay(1000);
  digitalWrite(led, LOW);
  delay(1500);
}</code></pre>

[Código blink con loop infinito en repositorio.](https://github.com/renenilo1/probable-chainsaw/blob/master/bucleLoop-Blink.ino)

## Código Blink, Loop y For
Existe otro tipo de bucle llamado "for" que corresponde a un bucle con una cantidad de ciclos de repetición determinados, y dicha cantidad es definida por el usuario.

Igual que en el caso anterior, en el primer bloque se definen las variables a utilizarse para el código; y en el segundo el bucle for se define adentro de un loop, y en el interior se definen entre paréntesis como un símil de un contador la variable que define el ciclo for. En orden adentro del paréntesis se le asigna un valor arbitrario a una variable auxiliar como "int j=1", a través de ";" luego se define el límite superior hasta el que se planea llegar como "j<=11" luego a través de una separación nuevamente, se define el paso de la variable en este caso "j++" es un equivalente de "j=j+1". El resto del código es independiente del tipo de bucle que se esté llamando.
<pre><code>void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}
void loop() {
 for (int j=1; j<=11; j++)
  {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000*j);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000*j);
  }
}
</code></pre>
[Código blink con bucle for en repositorio.](https://github.com/renenilo1/probable-chainsaw/blob/master/bucleFor-Blink.ino)
# Errores de compatibilidad
Los errores generados en la conexión de la placa arduino con el computador, tienen lugar por un error en los controladores asignados al puerto en que la placa está conectada, de modo que se requiere de una actualización del mismo controlador, una versión específica o un complemento para poder darle uso a través del software de arduino.

# Conclusiones
Los objetivos de la experiencia son la familiarización de estudiantes con elementos sencillos de trabajo para la confección de un circuito simple y establecer un control sobre este mediante el software arduino, dichos objetivos se cumplen en la medida que los códigos en cuestión permiten la realización de los códigos para un blink con los bucles correspondientes.