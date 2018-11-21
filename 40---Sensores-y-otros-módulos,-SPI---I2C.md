<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>40- Sensores y otros módulos, SPI / I2C</h3>

<img src="https://images-na.ssl-images-amazon.com/images/I/81r%2B5XJkQhL._SY450_.jpg" width="480">

<p>&nbsp;</p>

Actualmente existe una enorme variedad de sensores disponibles para plataforma Arduino, pasando de simples lecturas analógicas de temperatura a otros involucrados en cálculos complejos como los utilizados en IMUs (Inerthial Measurement Units), es decir, acelerómetros, giróscopos y magnetómetros.

No obstante, la catalogación se puede simplificar a 4 grandes grupos, según el proceso de conexión y lectura:

* <b>De forma directa por puerto digital</b>: por ejemplo cuando leemos un infrarrojo para detectar el paso o no de un obstáculo, solo nos interesa el cambio de estado del puerto, no una magnitud. Similar situación con sensores como los de inclinación (tilt), infrarrojos de detección de movimiento y otros.

* <b>De forma directa por puerto analógico</b>: en este caso el sensor emite un voltaje dentro del rango de lectura aceptado por las entradas analógicas de Arduino, que podrá leerse y mapearse fácilmente al rango final deseado. Un simple LM35 por ejemplo, brinda una salida de voltaje que es linealmente proporcional a la temperatura ambiente, en una banda de -55 a +150 grados centígrados.

En ambos casos, los sensores presentarán 3 pines (2 de alimentación + 1 de señal para realizar la lectura).

* <b>De forma indirecta mediante procesador interno y librería</b>: en muchas situaciones no podremos efectuar una lectura binaria o analógica directa, pero igualmente la operación será muy sencilla. Un sensor como el DHT11 o el DHT22 por ejemplo, presenta 4 pines (aunque normalmente se utilizan 3: alimentación + señal), pero cuenta con un procesador interno que realiza el cálculo previo, la comunicación se efectúa con señales temporizadas propias. Si a ésto le sumamos el uso de una librería, podremos obtener los datos finales de manera rápida en nuestro código.

* <b>De forma indirecta, con procesamiento interno + librería, y protocolo standard I2C / SPI</b>: tanto para sensores como otros dispositivos (displays, etc), cuando la comunicación requiere mayores características, se pasa a utilizar directamente un protocolo standarizado que permite otro nivel de tráfico de datos. Hablaremos de este tema en mayor detalle en otro apartado, pero sintéticamente, si un sensor compatible Arduino no cae en una de las 3 opciones anteriores, muy probablemente trabajará con protocolo I2C o SPI, salvo raras excepciones.

Los protocolos I2C y SPI no son nuevos, se han utilizado por años en diferentes aplicaciones y han sido asimilados en el mundo Arduino, con lo cual una gran cantidad de dispositivos los soportan, algunos de ellos incluso pueden utilizarse con ambos, dependerá del caso.

<p>&nbsp;</p>

<b>Verificaciones previas en la utilización de sensores</b>

* <b>Voltaje según hoja de datos del fabricante</b>: si el sensor opera solo con 3.3V, 5V, ambos, o un valor particular. Hay casos en los cuales el sensor podrá operar en un rango de voltaje sin muchos problemas, brindando una salida confiable. En otros, simplemente no funcionará, se dañará si el voltaje no es el adecuado, o mantendrá una salida pero totalmente fluctuante e imprecisa.

* <b>Frecuencia de lectura</b>: dependiendo del tipo de sensor, de si efectúa o no un procesamiento interno y demás detalles, cambiará enormemente la frecuencia de lectura con la que podremos acceder a sus datos, pasando de unos pocos milisegundos a tal vez 1 o varios segundos. Es importante tener en claro este punto, ya que una lectura a una frecuencia demasiado alta para un sensor dado, simplemente generará problemas e imprecisión en los datos.

* <b>Tipo de lectura</b>: según la tabla sugerida más arriba, para saber si lo leeremos mediante entrada digital o analógica, con código directo o mediante alguna librería que nos simplifique el proceso.

* <b>Instalación</b>: obviamente este apartado no es exclusivo de Arduino y su código, sino de los detalles físicos necesarios en la instalación para que el sensor brinde una salida correcta. Si por ejemplo estamos intentando sensar el paso de una barrera con un infrarrojo, pero la barrera se ubica demasiado lejos, el sensor sencillamente no la detectará. Un sensor de temperatura mal ubicado hará que un elemento calefactor o refrigerante arranque o pare constantemente, sin ser un problema ni del propio sensor, ni del código.

> Teniendo en claro estos pasos, podremos chequear y poner a funcionar cualquier sensor que tengamos necesidad de utilizar, independientemente del tipo de magnitud que mida o el control que efectúe.