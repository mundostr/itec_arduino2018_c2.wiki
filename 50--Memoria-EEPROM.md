# **FUNDACION INSTITUTO TECNOLOGICO RAFAELA**
## **Taller Arduino Adultos 2018**

### 50 - Memoria EEPROM

Los micros de la plataforma Arduino operan con una estructura de memoria del siguiente tipo:

* <b>FLASH</b>: no volátil, su contenido permanece entre reinicios, solo se modifica en cada actualización (upload) que realicemos. Es la memoria principal donde se almacenan el bootloader y el código (sketch) que cargamos a nuestro microcontrolador.

* <b>SRAM (Static Random Access Memory)</b>: volátil, su contenido no permanecerá entre reinicios del Arduino. Es utilizada normalmente por el programa principal para el manejo de variables.

* <b>EEPROM (Electrically Erasable Programmable Read Only Memory)</b>: no volátil, modificable desde el propio programa almacenado en la FLASH. Comparativamente con las otras dos memorias, es pequeña, un poco más lenta que la SRAM y de lectuar secuencial byte a byte, por lo cual se reserva para almacenar solo datos pequeños de configuración, calibración y ajustes iniciales que se pueden recuperar fácilmente desde el código principal.

> Atención!: tanto las memorias EEPROM como las FLASH, tienen un número LIMITADO de ESCRITURAS, generalmente de unos 100.000 ciclos. Esto no es para preocuparse ya que en la vida útil normal de cualquier placa de prototipado, es un valor más que suficiente para probar todo lo necesario, solo deberá ponerse cuidado en el caso de las EEPROM, cuando se deseen actualizar datos continuamente, situación que tampoco es la habitual. Para LECTURA no hay inconvenientes.

Más info en <a href="https://aprendiendoarduino.wordpress.com/2017/06/21/memoria-flash-sram-y-eeprom-3/">https://aprendiendoarduino.wordpress.com/2017/06/21/memoria-flash-sram-y-eeprom-3/</a>

<p>&nbsp;</p>

Si bien tampoco resulta difícil escribir manualmente código para trabajar con EEPROM, nos centraremos en una opción cómoda a través de la librería EEPROMex, que puede agregarse fácilmente al IDE de Arduino a través de su gestor. Observemos el siguiente código para Arduino UNO:

````
#include <EEPROMex.h>

int direccionEeprom = 0;
float valor = 16.9;

void setup() {
  Serial.begin(38400);

  if (EEPROM.updateFloat(direccionEeprom, valor)) {
    Serial.println("Actualizado");
  }
}

void loop() {
}
````

Mediante una sola línea <i>(EEPROM.updateFloat(direccionEeprom, valor)</i>, podemos grabar sin problemas el contenido <i>valor</i> en la dirección de memoria que comienza en <i>direccionEeprom</i>. Si en lugar de grabarlo, querríamos leerlo, cambiamos por:

````
float lectura = EEPROM.readFloat(direccionEeprom);
````

Así de sencillo, cubrimos escritura y lectura de la memoria, pero debemos siempre tener presentes algunos puntos:

* El tipo de dato a grabar, que definirá cuántas direcciones de memoria ocupará cada dato. En el ejemplo deseamos cargar un número con decimales (float, 16.9), por ende empleamos <i>updateFloat()</i>, pero la librería nos brinda también otros métodos: <i>updateByte, updateInt, updateLong, updateDouble</i>. Si necesitamos almacenar más de un dato, tendremos que calcular correctamente el valor <i>direccionEeprom</i> donde se debe comenzar a escribir el siguiente, como veremos en próximo ejemplo.

* La diferencia entre funciones write y update. Así como aplicamos <i>updateFloat()</i>, podríamos haber utilizado <i>writeFloat</i> y el resultado hubiese sido el mismo, pero hay una diferencia importante entre ellas: <b>write</b> sobreescribe siempre el contenido, es decir, la operación de escritura se realiza sí o sí; <b>update</b> verifica con una lectura previa byte a byte, y SOLO si el contenido a grabar es distinto, efectúa la operación de escritura. Esto nos permite prolongar la vida útil de escritura de la EEPROM y reducir también el tiempo general de ejecución de código.

Entonces, si tenemos que almacenar -digamos- 3 valores, aplicamos el siguiente código:

````
#include <EEPROMex.h>

const tipoVar = 4;
const byte CTD_VALORES = 3;
const float valores[CTD_VALORES] = { 15.93, 18, 7.84 };

void setup() {
  Serial.begin(38400);

  byte inicio = 0;
  for (byte x = 0; x < CTD_VALORES; x++) {
      if (EEPROM.updateFloat(inicio, valores[x])) {
        Serial.println("Valor " + String(valores[x]) + " almacenado");
      }
      inicio += tipoVar;
  }
}

void loop() {
}
````

Hemos definido una matriz <i>valores</i>, de tamaño CTD_VALORES (3), ya que ahora deseamos guardar 3 valores en lugar de 1. Estos son de tipo float, por lo tanto:

> float = 32 bits = 4 bytes

Cada valor a guardar, ocupará 4 bytes en EEPROM, por ende al momento de utilizar <i>updateFloat</i>, deberemos ir modificando la dirección donde comenzará a escribir, sumando de a 4 (<i>tipoVar</i>), a efectos de no "superponer" las grabaciones. Para ello aprovechamos una variable adicional <i>inicio</i>, que incrementamos de a 4, así <i>EEPROM.updateFloat(inicio, valores[x]</i>, reposicionará el inicio de grabación cada 4 bytes, como corresponde para un float. Si pasáramos a grabar un <i>int</i> por ejemplo, cambiaríamos <i>tipoVar</i> por 2 para que el código continuara funcionando sin problemas y guardando los datos en espacios de memoria consecutivos.

<b>Lectura</b>

Para la lectura, solo reemplazamos el <i>update()</i> por el <i>read()</i>, el ciclo quedaría:

````
float lectura;
const tipoVar = 4;
const CTD_VALORES = 3;

byte inicio = 0;
for (byte x = 0; x < CTD_VALORES; x++) {
  lectura = EEPROM.readFloat(inicio);
  Serial.println("Valor leído: " + String(lectura));
  inicio += tipoVar;
}
````

Siendo los valores guardados de tipo float:

* Valor 1: inicia en posición 0 de EEPROM (0, 1, 2 y 3).
* Valor 2: inicia en posición 4 de EEPROM (4, 5, 6 y 7).
* Valor 3: inicia en posición 8 de EEPROM (8, 9, 10 y 11).

> <b>Cuidado!: estos códigos son completamente válidos para plataformas Arduino UNO y compatibles, no así para otras variantes como plataformas ESP8266 o ESP32, donde el manejo de EEPROM es algo distinto, como veremos oportunamente</b>.

<p>&nbsp;</p>

<b>La comodidad de sizeof()</b>

Hasta el momento nos hemos manejado con valores fijos en los ciclos que recorren matrices, es decir, si tenemos una matriz con 5 items dentro, y deseamos recorrerla, escribimos:

````
for (byte x = 0; x < 5; x++) {
  // Ejecutamos el código necesario para cada item de la matriz
}
````

recordando que la numeración de índices de matriz comienza por 0, entonces teniendo un contenido de 5 items, el ciclo <i>for</i> con límite <i>x < 5</i> es correcto, ya que ciclará los índices 0, 1, 2, 3 y 4, recorriendo todos los items.

Si deseamos automatizarlo, o si tenemos necesidad de trabajar con matrices de tamaño variable (resultados de logueo de sensores por ejemplo), en las cuales no sabemos la cantidad exacta de items contenidos, podemos calcular el límite de ciclo de esta forma:

````
const float MATRIZ[] = { 6.5, 3.1, 5.5 };

for (byte x = 0; x < sizeof(MATRIZ) / sizeof(float); x++) {
  // Ejecutamos el código necesario para cada item de la matriz
}
````

<i>sizeof(MATRIZ)</i> nos retorna el tamaño total en <b>bytes</b> de la matriz, mientras que <i>sizeof(float)</i> nos devuelve el tamaño en <b>bytes</b> de un float (es decir, 4), que es el tipo de dato con el cual hemos declarado la matriz. Dividiendo los bytes totales sobre los bytes de cada dato, obtendremos la cantidad de items. En el ejemplo sería 12 / 4 = 3.