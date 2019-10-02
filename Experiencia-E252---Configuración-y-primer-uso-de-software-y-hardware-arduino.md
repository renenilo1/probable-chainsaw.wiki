# Resumen
# Cómo funciona un LED
## Diodos
## LED's
# Errores de compatibilidad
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
