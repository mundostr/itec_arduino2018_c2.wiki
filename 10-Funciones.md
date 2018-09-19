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

<b>Funciones, argumentos y retorno</b>

No estamos limitados solo a encapsular código en funciones, podemos también pasar <i>argumentos</i> a las mismas para que utilicen en el código que contienen, y devolver valores si es necesario. Supongamos que necesitamos imprimir por consola una línea de trazos, pero de longitud variable:

```
void setup() {
  Serial.begin(38400);
  Serial.println("Todo OK");
  lineaTrazos(20);
}

void loop() {
  /* Otras líneas de código que necesitamos ejecutar */
  lineaTrazos(20);
  /* Más líneas de código */
  lineaTrazos(8);
}

void lineaTrazos(byte longitud) {
  for (byte x = 1; x <= longitud; x++) {
    Serial.print("-");
  }
  Serial.println();
}
```

Empleando una función y pasándole un argumento (byte longitud), podemos encapsular y organizar el código, dejando una llamada limpia en los lugares donde necesitamos la línea. Obviamente en cada uno de esos lugares, en vez de repetir el ciclo for, simplemente invocamos a la función y le pasamos el argumento para indicarle de qué longitud queremos la línea.