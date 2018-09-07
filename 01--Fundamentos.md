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

<p>&nbsp;</p>

<b>Componentes electrónicos tradicionales</b>

Siempre resulta útil un repaso de los componentes analógicos de uso común, que vemos en todo circuito pero muchas veces olvidamos su comportamiento básico. En el caso de Arduino, al utilizar placas preensambladas, no tendremos necesidad de soldar desde cero este tipo de elementos, pero es bueno tener frescos los detalles de cada uno para entender su utilidad en los diferentes proyectos que realicemos:

<b>Resistencia</b>

La resistencia es un elemento pasivo que se opone al paso de corriente, permitiéndonos por lo tanto controlar voltaje y corriente en nuestros circuitos. Su medida se expresa en Ohms. Puede ser tanto del tipo <i>fijo</i> como <i>variable</i>, también tenemos <i>especiales</i> aplicadas a distintas variantes de sensores.

<img src="https://ardronics.files.wordpress.com/2016/01/tipos-de-resistencias1.jpg?w=320&h=204" width="400">

Dentro de las <i>fijas</i>, las de carbón son las que encontraremos en cualquier casa de electrónica y podremos soldar fácilmente a nuestras placas. Estas resistencias utilizan una codificación de colores para identificar su tamaño, obtendremos las equivalencias en muchas calculadoras online, como por ejemplo:

<a href="https://es.rs-online.com/web/generalDisplay.html?id=infozone/calculators&file=4band">Calculadora online resistencias carbón</a>

También tenemos las de <i>superficie</i>, las que en lugar de codificación de colores emplean una numérica, que puede ser de varios tipos, pero como el caso anterior, es fácil recurrir a una calculadora si no se recuerda un código específico:

<a href="https://www.inventable.eu/2014/07/05/como_se_leen_las_resistencias_smd/">Lectura códigos resistencias superficie</a>

<b>Potenciómetro</b>

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Potentiometer.jpg/245px-Potentiometer.jpg" width="250">

El potenciómetro es también una resistencia, pero que puede ser regulada para modificar su salida. Existen diversos tipos, tanto de regulación por rotación como por deslizamiento, de tipo lineal, logarítmico, antilogarítmico y otros. Más info en <a href="http://ziickpaininfiniteoo.blogspot.com/2011/11/potenciometro.html">tipos de potenciómetros</a>. Es un elemento de gran utilidad para disponer de una posibilidad de regulación física dentro del esquema del circuito, a veces también cumplen funciones más activas como por ejemplo en la operación de pequeños servomotores y otros.
