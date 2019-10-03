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
Llamados así por la sigla de su nombre en inglés _light emitting diode_, y cómo el mismo lo indica son diodos que actúan como resistencias semi-conductoras que emiten luz al ser atravesadas por una corriente.
# Códigos para arduino
## Código Blink y Loop
<pre><code>int led=13;
void setup() {
  // put your setup code here, to run once:
  pinMode(led,OUTPUT);
}
void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(led, HIGH);
  delay(1000);
  digitalWrite(led, LOW);
  delay(1500);
}</code></pre>
## Código Blink,Loop y For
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
# Errores de compatibilidad
Los errores generados en la conexión de la placa arduino con el computador, tienen lugar por un error en los controladores asignados al puerto en que la placa está conectada, de modo que se requiere de una actualización del mismo controlador, una versión específica o un complemento para poder darle uso a través del software de arduino.