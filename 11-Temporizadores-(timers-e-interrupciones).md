<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>11- Temporizadores (timers e interrupciones)</h3>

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

<p>&nbsp;</p>

<b>La opción millis()</b>

<b>Una de las formas de solucionar ésto, es utilizar la función <i>millis()</i>, la cual devuelve el número de milisegundos transcurridos desde que se comenzó a ejecutar el programa actual</b>. Esta función obtiene la información de un timer interno que se incrementa constantemente, hasta llegar a un <i>overflow</i> en aprox. 50 días, comenzando nuevamente desde 0, por ende si en nuestra aplicación necesitamos dejar operando desatendido el micro por más de 50 días, tendremos que contemplar en el código este retorno a 0, para el resto de los casos ese límite será mucho más que suficiente.

Si chequeamos constantemente el retorno de <i>millis()</i> y lo evaluamos dentro de una condición, podremos llevar un control de tiempo preciso para ejecutar procesos a intervalos definidos:

```
const long INTERVALO = 60000;

unsigned long ahora;
unsigned long tiempoAnterior = 0;

void setup() {
}

void loop() {
  ahora = millis();

  if (ahora - tiempoAnterior >= INTERVALO) {
    // Ejecutamos el código que deseemos y por último actualizamos tiempoAnterior
    tiempoAnterior = ahora;
  }
}
```

Podemos ver que hemos definido 2 variables de tipo <i>unsigned long</i>, una para guardar el valor de <i>millis()</i>, y la otra para llevar un registro del último momento en el cual se ejecutó el intervalo. En cada ciclo, <i>ahora</i> se actualiza al valor correspondiente devuelto por <i>millis()</i> y se ejecuta el condicional.

En el condicional, restamos al valor de tiempo actual, el que tenemos almacenado en tiempoAnterior, y lo comparamos con nuestro INTERVALO, cuando esa resta iguale o supere a INTERVALO, significará que ese período de tiempo habrá transcurrido, la condición será <i>verdadera</i> y por lo tanto se ejecutará lo que esté dentro del <i>if()</i>. Allí haremos lo que necesitemos, y por último actualizaremos <i>tiempoAnterior</i> al valor de <i>ahora</i>, para mantener la frecuencia en funcionamiento.

En el ejemplo, INTERVALO está fijado en 60000 (milisegundos = 60 segs = 1 min), es decir, queremos ejecutar un determinado código, una vez por minuto.

Si tomamos un ciclo al azar para analizarlo, supongamos a los 10 segundos de iniciado el programa:

* <i>ahora</i> = 10000
* <i>tiempoAnterior</i> = 0
* INTERVALO = 60000
* Condición if: 10000 - 0 >= 60000: false

Antes del primer minuto, la condición se evaluará constantemente a falso. Veamos la situación al llegar al primer minuto:

* <i>ahora</i> = 60000
* <i>tiempoAnterior</i> = 0
* INTERVALO = 60000
* Condición if: 60000 - 0 >= 60000: true

Ahora la condición se cumple y por lo tanto se ingresa a ejecutar el codigo contenido en el <i>if</i>. Al final de este código, se actualiza <i>tiempoAnterior</i>, esto es muy importante.

Si nos fijamos entonces qué sucede al minuto y medio de iniciado el código:

* <i>ahora</i> = 90000
* <i>tiempoAnterior</i> = 60000 (ya no es 0, se actualizó en el último ingreso al <i>if</i>)
* INTERVALO = 60000
* Condición if: 90000 - 60000 >= 60000: false

En cada condición validada como verdadera, se actualizará <i>tiempoAnterior</i> al valor actual de <i>ahora</i>, en saltos de 60000 milisegundos en este ejemplo (o por supuesto, cualquier valor que coloquemos en INTERVALO). De allí en más la condición volverá a false hasta que transcurra nuevamente el plazo de INTERVALO.

Si suponemos que ya estamos en el minuto 2 luego de iniciar el código:

* <i>ahora</i> = 120000
* <i>tiempoAnterior</i> = 60000
* INTERVALO = 60000
* Condición if: 120000 - 60000 >= 60000: true

Otra vez la condición valida como true, se vuelve a ejecutar su código interno y <i>tiempoAnterior</i> se actualiza, continuando de esa manera la frecuencia sin problemas.

<p>&nbsp;</p>

<b>millis() mediante librerías</b>

<b>ellapsedMillis</b>

Si no queremos plantear las condiciones de <i>millis()</i> manualmente, podemos aprovechar alguna librería escrita a tal efecto, como elapsedMillis:

```
#include <elapsedMillis.h>

bool estadoLed = LOW;
const byte PIN_LED = 13;
const byte INTERVALO_LED = 100;

elapsedMillis timer01;

void setup() {
  pinMode(PIN_LED, OUTPUT);
}

void loop() {
  if (timer01 >= INTERVALO_LED) {
    estadoLed = !estadoLed;
    digitalWrite(PIN_LED, estadoLed);
    timer01 = 0;
  }
}
```

Al incluir la librería <i>elapsedMillis</i>, se vuelve disponible en nuestro código una clase del mismo nombre, con la cual podemos definir un objeto (línea <i>elapsedMillis timer01;</i>) para controlar los intervalos de tiempo. Una vez disponible el objeto, simplemente lo comparamos con la constante de intervalo que hayamos definido (<i>INTERVALO_LED</i>) para saber cuánto tiempo ha transcurrido, y ejecutamos dentro de la condición el código que necesitemos, sin olvidar resetear a 0 (<i>timer01 = 0;</i>) para comenzar a controlar el próximo intervalo.

<b>softTimer</b>

Otra librería muy cómoda para manejo de tareas, es softTimer, que puede ser incluida con facilidad desde el gestor del IDE. <b>Atención!: para que opere correctamente, se deberá agregar también la librería pciManager al entorno de trabajo de Arduino</b>.

Con un sencillo código, podemos apreciar la forma práctica de trabajo de la librería, individualizando directamente las tareas a través de funciones definidas por el usuario:

```
#include <SoftTimer.h>

const byte LED = 13;

void salirPorConsola(Task *tarea) {
  Serial.println(millis());
}

void parpadear(Task *tarea) {
  digitalWrite(LED, !digitalRead(LED));
}

Task tarea1(3000, salirPorConsola);
Task tarea2(200, parpadear);

void setup() {
  Serial.begin(38400);
  pinMode(LED, OUTPUT);
  SoftTimer.add(&tarea1);
  SoftTimer.add(&tarea2);
}
```

Podemos ver que la librería nos brinda un objeto <i>Task</i>, mediante el cual creamos todas las tareas que necesitamos, indicando el intervalo de ejecución (en milisegundos), y la función que se debe ejecutar en cada caso. En el <i>setup()</i> solo activamos las tareas usando el método <i>add</i> y las mismas se efectivizan de inmediato (en el ejemplo el led cambiará de estado cada 200 ms y se imprimirá por consola el valor actual de millis() cada 3000 ms).

<b>Puede verse que en este código no hemos definido la tradicional función <i>loop()</i>, esto NO es un error, en este caso la librería utiliza su propia redefinición, con lo cual no necesitamos colocar a <i>loop()</i> en nuestro código</b>.

De acuerdo al tipo de proyecto, complejidad y conveniencia, podemos elegir arbitrariamente el manejar un control de tiempo utilizando directamente llamadas a <i>millis()</i> o mediante una librería como hemos visto en los ejemplos.

<p>&nbsp;</p>

<b>Interrupciones de hardware</b>

Hasta el momento nos hemos manejado con tareas periódicas, es decir, ejecutadas a intervalos regulares de tiempo, controlados mediante <i>millis()</i>. Si por ejemplo necesitábamos estar atentos al cambio de estado de un botón, definíamos un intervalo razonable (50 o 100 ms), y chequeábamos cada vez que transcurría ese tiempo, si el estado había cambiado.

El método es funcional, no tiene nada de malo, sin embargo presenta algunas desventajas cuando lo aplicamos a <i>eventos</i> que no sabemos en qué momento se producirán: un botón de inicio / parada por ej, se puede pulsar de inmediato o no, de cualquier manera con este método estaremos chequeando repetidamente cada 100 ms (este mecanismo de consulta repetida de entradas se suele llamar "poll" en inglés). La desventaja principal es el mayor consumo de procesamiento y energía.

> Aquí surge la opción de <b>interrupciones de hardware</b>, otra variante en microcontroladores para atender justamente a <i>eventos</i> no programados. Las interrupciones hw asocian una función definida por el usuario (ISR = Interruption Service Routine) a un <i>evento</i> de cambio de estado en un pin físico, con prioridad total, es decir, ni bien se sucede el evento, el micro deriva la ejecución al contenido de la función ISR relacionada, y tan pronto ésta termina, retorna al flujo principal, en el lugar exacto donde lo había interrumpido, y continúa desde allí (lógicamente todo esto se sucede en microsegundos).
