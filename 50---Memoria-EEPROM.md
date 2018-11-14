# **FUNDACION INSTITUTO TECNOLOGICO RAFAELA**
## **Taller Arduino Adultos 2018**

### Memoria EEPROM

Los micros de la plataforma Arduino operan con una estructura de memoria del siguiente tipo:

* <b>FLASH</b>: no volátil, su contenido permanece entre reinicios, solo se modifica en cada actualización (upload) que realicemos. Es la memoria principal donde se almacenan el bootloader y el código (sketch) que cargamos a nuestro microcontrolador.

* <b>SRAM (Static Random Access Memory)</b>: volátil, su contenido no permanecerá entre reinicios del Arduino. Es utilizada normalmente por el programa principal para el manejo de variables.

* <b>EEPROM (Electrically Erasable Programmable Read Only Memory)</b>: no volátil, modificable desde el propio programa almacenado en la FLASH. Comparativamente con las otras dos memorias, es pequeña, un poco más lenta que la SRAM y de lectuar secuencial byte a byte, por lo cual se reserva para almacenar solo datos pequeños de configuración, calibración y ajustes iniciales que se pueden recuperar fácilmente desde el código principal.

> Atención!: tanto las memorias EEPROM como las FLASH, tienen un número LIMITADO de ESCRITURAS, generalmente de unos 100.000 ciclos. Esto no es para preocuparse ya que en la vida útil normal de cualquier placa de prototipado, es un valor más que suficiente para probar todo lo necesario, solo deberá ponerse cuidado en el caso de las EEPROM, cuando se deseen actualizar datos continuamente, situación que tampoco es la habitual. Para LECTURA no hay inconvenientes.

Más info en <a href="https://aprendiendoarduino.wordpress.com/2017/06/21/memoria-flash-sram-y-eeprom-3/">https://aprendiendoarduino.wordpress.com/2017/06/21/memoria-flash-sram-y-eeprom-3/</a>

<p>&nbsp;</p>

Si bien tampoco resulta difícil escribir manualmente código para trabajar con EEPROM, nos centraremos en una opción cómoda a través de la librería EEPROMex, que puede agregarse fácilmente al IDE de Arduino a través de su gestor. Observemos el siguiente código:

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

* El tipo de dato a grabar, que definirá cuántas direcciones de memoria ocupará cada dato. En el ejemplo deseamos cargar un número con decimales (float, 16.9), por ende empleamos <i>updateFloat()</i>, pero la librería nos brinda también otros métodos: <i>updateByte, updateInt, updateLong, updateDouble</i>.

* La diferencia entre funciones write y update. Así como aplicamos <i>updateFloat()</i>, podríamos haber utilizado <i>writeFloat</i> y el resultado hubiese sido el mismo, pero hay una diferencia importante entre ellas: <b>write</b> sobreescribe siempre el contenido, es decir, la operación de escritura se realiza sí o sí; <b>update</b> verifica con una lectura previa byte a byte, y SOLO si el contenido a grabar es distinto, efectúa la operación de escritura. Esto nos permite prolongar la vida útil de escritura de la EEPROM y reducir también el tiempo general de ejecución de código.