# **FUNDACION INSTITUTO TECNOLOGICO RAFAELA**
## **Taller Arduino Adultos 2018**

### Memoria EEPROM

Los micros de la plataforma Arduino operan con una estructura de memoria del siguiente tipo:

* <b>FLASH</b>: no volátil, su contenido permanece entre reinicios, solo se modifica en cada actualización (upload) que realicemos. Es la memoria principal donde se almacenan el bootloader y el código (sketch) que cargamos a nuestro microcontrolador.

* <b>SRAM (Static Random Access Memory)</b>: volátil, su contenido no permanecerá entre reinicios del Arduino. Es utilizada normalmente por el programa principal para el manejo de variables.

* <b>EEPROM (Electrically Erasable Programmable Read Only Memory)</b>: no volátil, modificable desde el propio programa almacenado en la FLASH. Comparativamente con las otras dos memorias, es pequeña, un poco más lenta que la SRAM y de lectuar secuencial byte a byte, por lo cual se reserva para almacenar solo datos pequeños de configuración, calibración y ajustes iniciales que se pueden recuperar fácilmente desde el código principal.

> Atención!: tanto las memorias EEPROM como las FLASH, tienen un número LIMITADO de ESCRITURAS, generalmente de unos 100.000 ciclos. Esto no es para preocuparse ya que en la vida útil normal de cualquier placa de prototipado, es un valor más que suficiente para probar todo lo necesario, solo deberá ponerse cuidado en el caso de las EEPROM, cuando se deseen actualizar datos continuamente, situación que tampoco es la habitual. Para LECTURA no hay inconvenientes.

<p>&nbsp;</p>

Si bien su uso a primera vista no resulta tan claro y cómodo, tampoco es difícil la implementación de código para poder leer o escribir