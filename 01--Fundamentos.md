<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>01- Fundamentos</h3>

<b>Corriente eléctrica</b>: movimiento de cargas eléctricas desde un generador o fuente hacia un componente destino, a través de un circuito conductor. Para originar este movimiento, es necesario que en la fuente se produzca una fuerza electromotriz que cree una diferencia de potencial entre los terminales.

<b>Voltaje</b>: es la diferencia de potencial o tensión, medida en voltios (V).

<b>Intensidad</b>: es el volumen de electricidad que circula en un conductor por unidad de tiempo, medida en amperes (A).

<b>Resistencia</b>: es la dificultad que ofrece el conductor al paso de la corriente eléctrica, medida en ohmios (R, Ω).

<h3><a href="https://tuelectronica.es/que-es-la-ley-de-ohm-y-como-se-aplica/" target="_blank">Ley de Ohm</a></h3>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Ley_de_ohm_-_Organigrama.jpg/250px-Ley_de_ohm_-_Organigrama.jpg">

Ley fundamental de los circuitos eléctricos, que postula las relaciones existentes entre la diferencia de potencial aplicada (V), la intensidad de corriente circulante (I) y la resistencia (R) de un circuito. Establece que:

<b>la intensidad de corriente (I) que atraviesa un circuito, es directamente proporcional al voltaje (V) aplicado, e inversamente proporcional a la resistencia (R) del mismo</b>

Con esta expresión, podremos fácilmente calcular cualquier magnitud a partir de las 2 restantes, manteniendo una condición de equilibrio en el circuito.

<h3><b>Microcontroladores</b></h3>

La electrónica de <b>microcontroladores</b>, opera con circuitos de <b>corriente continua</b>, siendo los <b>voltajes habituales 3.3 y 5V</b>. Es esencial tener siempre presente la polaridad para evitar conexiones inadecuadas, como así también los límites de voltaje y amperaje que tolera el micro y los distintos elementos que estaremos utilizando, para evitar sobrecargas, mal funcionamiento y voladuras de componentes.

Un <b>microcontrolador</b>, como se mencionó, trabaja con valores de <b>alimentación de 3.3 o 5V, con la posibilidad de manejar niveles reducidos de mAh por pin (normalmente de 20, 30 o 40 mAh máximo</b>), por lo cual siempre es <b>FUNDAMENTAL verificar ambas cosas antes de comenzar a trabajar</b>, tanto el voltaje de operación como el límite de amperaje que puede tolerar cada pin y el conjunto.

Mayores detalles sobre límites de corriente en Arduino:
[https://playground.arduino.cc/Main/ArduinoPinCurrentLimitations](https://playground.arduino.cc/Main/ArduinoPinCurrentLimitations)

<h3><b>Conexiones en serie y en paralelo</b></h3>

<img src="http://www.mundostreaming.tv/itec/arduino/imgs/con_serie.gif" width="250">

<b>Conexión en serie</b>: cuando un componente es conectado a continuación de otro, el mismo valor de corriente circulará por los distintos elementos. <b>La resistencia total del circuito será igual a la suma de las resistencias parciales</b>, con lo cual en el gráfico si cada foco tiene una R de 10k (R total 20k), la I será 9 / 20 = 0,45 mAh y la pot de 4,05 mW.

<img src="http://www.mundostreaming.tv/itec/arduino/imgs/con_paralelo.gif" width="250">

<b>Conexión en paralelo</b>: en este caso todos los componentes son alimentados al mismo tiempo (terminales de entrada y de salida unidos entre sí), cada uno limita su propia corriente. <b>La resistencia total del circuito será la inversa de la suma de las resistencias parciales</b>, (1/RT = 1/R1 + 1/R2), con lo cual en el gráfico la R total será 1/RT = 1 / 10 + 1 / 10; 1/RT = 0,2; RT = 1 / 0,2 = 5, la I será 9 / 5 = 1,8 mAh y la pot de 16,2 mW.