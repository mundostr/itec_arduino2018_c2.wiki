<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>10- Funciones</h3>

En los códigos que hemos escrito hasta el momento, hemos tenido oportunidad de utilizar funciones predefinidas del entorno Arduino, las propias <i>setup()</i> y <i>loop()</i> por ejemplo, pero no hemos hablado sobre los detalles de uso de este tipo de estructuras.

<b>Sintéticamente, una función es un bloque de código identificado bajo un nombe arbitrario, que no se ejecuta de forma directa sino al ser invocado a través de una llamada a la función</b>. Supongamos el siguiente ejemplo básico:

```
float valor = 22.38;
float resultado;

void setup() {
  Serial.begin(38400);
  resultado = PI * valor;
  Serial.print("Resultado: ");
  Serial.println(resultado); 
}

void loop() {
}
```

Tomamos un valor decimal <i>valor</i> y calculamos un resultado multiplicándolo por 3.14 (aprovechamos para ello la constante <i>PI</i> predefinida de Arduino). Podríamos reescribir el código para realizar el cálculo dentro de una función, declarándola e invocándola de esta manera:

```
float valor = 22.38;
float resultado;

void setup() {
  Serial.begin(38400);
  operacion();
  Serial.print("Resultado: ");
  Serial.println(resultado); 
}

void loop() {
}

void operacion() {
  resultado = PI * valor;
}
```

Cuando la ejecución del flujo principal de código alcance la llamada a <i>operacion()</i>, se redirigirá al bloque contenido dentro de la definición de la función (en este caso solo la línea resultado = PI * valor;), ejecutará este código y retornará a la secuencia inicial, siguiendo desde alli (con Serial.print("Resultado: "); y los demás comandos).

La palabra reservada <i>void</i> en la definición de operacion(), al igual que en <i>setup()</i> y <i>loop()</i>, se utiliza para indicar que la función no retorna ningún valor, solo ejecuta su contenido y vuelve al flujo principal. Veremos luego cómo se modifica esta definición cuando necesitamos retornar valores.

Si bien el ejemplo es válido, en primera instancia no parece muy atractivo, hemos escrito varias líneas más de código solo para lograr lo mismo. <b>La ventaja real de las funciones radica en una mejor organización del código, fundamentalmente cuando debemos reutilizar varias veces los mismos fragmentos, como veremos a continuación</b>.

<p>&nbsp;</p>

<b>Funciones y argumentos</b>

No estamos limitados solo a encapsular código en funciones, podemos también pasar <i>argumentos</i> a las mismas para que utilicen en el código que contienen. Supongamos que deseamos encender en secuencia 3 leds con intervalo de 2 segs, una y otra vez:

```
const byte LED1 = 3;
const byte LED2 = 4;
const byte LED3 = 5;

void setup() {
  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
}

void loop() {
  digitalWrite(LED1, LOW);
  digitalWrite(LED2, LOW);
  digitalWrite(LED3, LOW);

  for (byte x = LED1; x <= LED3; x++) {
    digitalWrite(x, HIGH);
    delay(2000);
  }
}
```