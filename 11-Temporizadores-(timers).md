<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>11- Temporizadores (timers)</h3>

Hasta el momento, <b>solo hemos efectuado un control de tiempo básico mediante llamadas a la función <i>delay()</i></b> en milisegundos. Si bien es válido, <b>esta solución implica que durante los momentos en los cuales se ejecute la espera, el microcontrolador no podrá atender nada más</b>, solo quedará al aguardo de cumplirse ese plazo para continuar:

```
void loop() {
  digitalWrite(13, HIGH);
  delay(500);
  digitalWrite(13, LOW);
  delay(500);
}
```

Con este simple código podemos parpadear infinitamente al led incorporado en el pin 13 del Arduino Uno (identificado también con la constante LED_BUILTIN), y si es solo esa tarea la que realizaremos, no existe problema, pero si necesitamos por ejemplo atender el parpadeo y simultáneamente quedar atentos a la pulsación de un botón, no será posible, el sistema simplemente hará caso omiso de cualquier pulsación que realicemos.

