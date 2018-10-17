<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>12- PWM (Pulse width modulation)</h3>

<p>&nbsp;</p>

Hasta el momento nos hemos manejado de forma digital, a través de las funciones de alto nivel <i>digitalRead()</i> y <i>digitalWrite()</i> que nos provee el entorno de Arduino. Con ellas podemos fácilmente leer o escribir a un pin de manera binaria (1 o 0, true o false, high o low, 5 o 0v, etc).

Hemos leído entradas analógicas mediante <i>analogRead()</i>, función que nos brinda la posibilidad de utilizar el conversor analógico digital (ADC) de nuestro Arduino UNO para leer una magnitud dentro de un rango, de acuerdo al voltaje de referencia (por defecto 5V). Esa lectura en el caso del UNO, dada la resolución de 10 bits de su ADC, variará entre 0 y 1023 en la salida de la función.

Esto en lo referente a entradas, sin embargo nuestro UNO no dispone de un DCA (conversor digital analógico), por ende cómo podemos manejarnos cuando necesitamos una SALIDA que no sea booleana, sino variable dentro de un rango?. En ese caso podemos emplear la técnica de PWM sobre cualquiera de los pines con soporte para ello.

<p>&nbsp;</p>

> <b>PWM (Pulse width modulation) es una técnica para modificar el ciclo de trabajo de una señal periódica (cuadrada o senoidal) a efectos de controlar la energía de salida o simplemente enviar información, es decir, se trata de un proceso digital para representar una salida analógica</b>.

<img src="https://upload.wikimedia.org/wikipedia/commons/4/49/Pwm_5steps.gif" width="400">

Con esta simple gráfica, apreciamos que <b>en PWM tanto el voltaje como la frecuencia de la señal permanecen CONSTANTES, lo que se modifica es el pulso de trabajo, es decir, cuánto tiempo la señal se encuentra en ALTO y cuánto en BAJO durante cada ciclo</b>.

<p>&nbsp;</p>

En nuestro Arduino UNO, podemos fácilmente trabajar con esta técnica usando la función <i>analogWrite()</i>, aplicada sobre los pines 3, 5, 6, 9, 10 y 11, que son los habilitados de forma predeterminada para PWM. Decimos de forma predeterminada, porque trabajando a bajo nivel, podríamos también aplicar PWM manualmente empleando cualquier pin, pero a efectos prácticos nos mantendremos bajo la comodidad de <i>analogWrite()</i>, siendo más que suficiente para una gran cantidad de proyectos.

Vayamos ahora con un ejemplo aplicando un simple led, pero que en lugar de encenderse al 100% o apagarse, pueda modular su intensidad de luz, esta modulación dependerá del valor recibido de un potenciómetro.

<img src="https://www.mundostreaming.tv/itec/arduino/imgs/arduino_pot_led.png" width="600">

````
const byte LED = 5;
const byte POT = A0;
int lectura, mapeo;

void setup() {
  pinMode(LED, OUTPUT);
  pinMode(POT, INPUT);
}

void loop() {
  lectura = analogRead(POT);
  mapeo = map(lectura, 0, 1023, 0, 255);
  analogWrite(LED, mapeo);
  delay(50);
}
````

Vemos que <i>analogWrite()</i>, aplicada a un pin PWM (5 en este caso), genera directamente la señal PWM hacia el led, permitiendo modular su brillo en lugar de solo encenderlo y apagarlo. El empleo de <i>map()</i> simplifica en una sola línea el mapeo del valor recibido de A0 (entre 0 y 1023) al rango 0 a 255 que requiere la salida PWM, siendo 0 equivalente a un pulso continuo de 0v y 255 a un pulso continuo de 5V (o el voltaje que se utilice como referencia). De esa forma, si por ej. analogWrite() se usa con un valor de 128, estaremos definiendo un pulso PWM (o duty cycle) del 50%, es decir, durante cada ciclo, la señal permanecerá la mitad del tiempo encendida, y la mitad apagada.

Podremos variar con rapidez y facilidad ese duty cycle entre 0 y 100 (0 a 255 dentro de la función) y controlar de esa forma la salida. Claramente no es de gran utilidad manejar la intensidad de un led, pero empleando los mismos conceptos manejaremos con gran precisión diferentes tipos de dispositivos, como servos y otros tipos de motores, los que sí resultarán de sumo provecho.