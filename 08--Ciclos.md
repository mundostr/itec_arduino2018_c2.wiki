<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>08- Ciclos de control</h3>

<p>&nbsp;</p>

<b>loop()</b>

Partiendo de la estructura básica de nuestro código, podemos ver un ciclo implícito:

```
void setup() {
}

void loop() {
}
```

Recordemos que ambas funciones deben encontrarse siempre en el código Arduino que utilicemos, setup() será ejecutada solo una vez al inicio, y lo que coloquemos dentro de <b>loop() se ejecutará secuencialmente de manera indefinida</b> mientras la placa permanezca energizada. <b>loop() por ende, es un ciclo indefinido</b>.

En oportunidades necesitaremos generar ciclos indefinidos, y en otras, ciclos que se ejecuten solo una determinada cantidad de veces.

<b>Ciclo for</b>

El ciclo <i>for</i> es una herramienta de uso habitual cuando necesitamos ejecutar comandos una cierta cantidad de veces, por ejemplo para incrementar una variable o recorrer una matriz. La sintaxis es:

```
for (byte i = 0; i < 4; i++) {
  contador = contador + 3;
}
```

Como vemos, definimos una variable índice (i) que en este caso es de tipo byte (0 a 255), ya que solo la usaremos en el rango 0 a < 4, es decir, a medida que se ejecute el <i>for</i> tomará los valores 0, 1, 2 y 3, en el próximo ciclo ya no se cumplirá la condición i < 4, y el <i>for</i> finalizará. 