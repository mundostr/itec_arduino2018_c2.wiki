<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>05- Consola y plotter serial en Arduino IDE</h3>

<p>&nbsp;</p>

<b>Consola</b>

<img src="http://mundostreaming.tv/itec/arduino/imgs/arduino_consola_serie.png" width="800">

Utilizando el menu <i>Herramientas -> Monitor Serie</i> del Arduino IDE, accedemos a la consola serial incorporada en el programa. Para poder abrir esta consola, necesitaremos que nuestro Arduino se encuentre conectado vía USB, y por supuesto, elegido el puerto correspondiente. Para manejarnos dentro del código, utilizaremos el objeto <i>Serial</i>, ya definido en las librerías incorporadas de Arduino.

<b>Inicialización de consola</b>

```
void setup() {
  Serial.begin(38400);
}
```

