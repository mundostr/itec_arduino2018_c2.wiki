<h1><b>FUNDACION INSTITUTO TECNOLOGICO RAFAELA</b></h1>
<h2><b>Taller Arduino Adultos 2018</b></h2>

<h3>04- Semana 1</h3>

<p>&nbsp;</p>

<b>Instalando lo necesario y repasando los primeros conceptos de programación</b>

Como ya hemos mencionado, la gran <b>versatilidad y comodidad de Arduino</b>, radica en la posibilidad de contar en <b>una única placa con los distintos elementos necesarios para grabar y probar código en microcontroladores, con una interfaz directa que permite enlazar fácilmente dicha placa con una PC</b>, notebook, netbook o celular. Por supuesto, esto <b>debe complementarse con un IDE (Entorno Integrado de Desarrollo) cómodo y accesible</b>, tanto para el programador avanzado como para el principiante, este es el IDE oficial de Arduino, descargable gratuitamente desde su página:

<b><a href="https://www.arduino.cc/en/Main/Software">https://www.arduino.cc/en/Main/Software</a></b>

La instalación del IDE es muy sencilla -tanto en Linux, como Windows y Mac- siguiendo los pasos del asistente el programa estará listo para utilizar en cuestión de un par de minutos, incluso puede descargarse una versión alternativa que no requiere privilegios para su ejecución. Cuenta con total soporte de lenguaje en español.

Una pantalla inicial típica del programa, es la siguiente:

<img src="https://support.content.office.net/es-es/media/e8c360e1-2b32-45db-b9d7-d43abc86af2f.png" width="900">

Este IDE no es más que un entorno simplificado, orientado específicamente a las necesidades de Arduino, el lenguaje de fondo utilizado en la programación es C++, pero como dijimos, bajo un entorno simplificado, que permite también tener cómodo acceso a las herramientas de líneas de comando para compilación y carga de código, pudiendo realizar los diferentes pasos de manera práctica a través de íconos y teclas de acceso rápido.

<p>&nbsp;</p>

<b>Estructura básica de un sketch de Arduino</b>

`void setup() { }`

`void loop() { }`

Antes de comenzar a programar nuestro Arduino, debemos entender algunos conceptos primarios de funcionamiento dentro de su estructura de programación.

Todo sketch Arduino contiene <b>2 bloques ensenciales: setup() y loop()</b>, el código contenido dentro de <b>setup() se ejecutará solo una vez al inicio</b>, y el que se encuentre dentro de <b>loop() se ejecutará indefinidamente</b> mientras el micro permanezca energizado.

<p>&nbsp;</p>

<b>Comenzando con los elementos de código</b>

<b>Constantes</b>

Las constantes, tal cual su nombre lo indica, <b>permiten definir un valor que no se alterará durante toda la ejecución del programa</b>. Existen 2 formas de notación:

`#define NOMBRE_CONSTANTE VALOR (ej: #define CONST01 3)`

`const tipo nombreVariable = valor (ej: const int pinLed = 3)`

El método #define es más antiguo y ampliamente difundido, aunque técnicamente el ideal es el 2do, mediante const, si bien en muchos casos a nivel práctico no generará inconvenientes uno u otro.