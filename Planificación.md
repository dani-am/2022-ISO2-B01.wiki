## Iteración 0
### Elicitación de requisitos
#### Versión 0.1.0

Estarían los requisitos de los peregrinos y los de los dueños de hostales, restaurantes, paradas de interés turístico…
Requisitos de los dueños de negocios:

1. Añadir un negocio o su información.
2. Borrar un negocio o su información.
3. Editar un negocio o su información.
4. Mostar un negocio o su información.
5. Hacer ofertas a los peregrinos de la red.
6. Leer los comentarios que pongan los peregrinos.
7. Responder los comentarios que pongan los peregrinos.
8. Requisitos de los peregrinos:
9. Planificar las etapas de su camino en función de sus recursos y su tiempo disponible.
10. Mostrar información de distintos caminos
11. Buscar diferentes recursos cercanos a la posición en la que se encuentren o buscando un punto de destino.
12. Mostar información sobre la etapa en curso y las restantes.
13. Añadir comentarios a los negocios
14. Hacer un blog sobre el camino recorrido donde se pueden compartir varias cosas como las fotos.
15. Requisitos no funcionales:
16. Número de negocios
17. Número de peregrinos que están usando la aplicación.
18. Numero de peregrinos que están satisfechos (al menos 4 estrellas en sus comentarios).
19. Análisis de las reseñas mas importantes de los peregrinos sobre los negocios visitados para posteriormente promocionarlos.

Cada requisito corresponde a un Caso de Uso. En la wiki estimamos unos requisitos de entre 6 y 12 por lo que en la reunión decidiremos cuales descartamos.

**ACTUALIZACIÓN DE REQUISITOS A CASOS DE USO TRAS LA REUNIÓN DEL MIÉRCOLES 26/10/22**

Requisito 1,2,3,4 de los dueños se unifican en un solo caso de uso. (modificación de dueños sobre negocios)
Requisito 6 y 7 de los dueños se unifican (leer y responder comentarios).
Requisitos 2 y 3 de los peregrinos se unifican en un solo caso de uso.
De los requisitos no funcionales se juntan el 2 y 3 como su el 3 fuese un filtro del 2.

### Asignación de casos de uso
PRIORIDADES:
1. Caso de uso 1, modificación de dueños.
2. Caso de uso 2, planificación de la ruta.
3. Caso de uso 3, creación de ofertas.
4. Caso de uso 4, mostrar información de distintos caminos
5. Caso de uso 5, buscar recursos según la ubicación y mostrar información.
6. Caso de uso 6, añadir comentarios.
7. Caso de uso 7, leer y responder los comentarios de los peregrinos.
8. Caso de uso 8, análisis de reseñas.
9. Caso de uso 9, número de peregrinos (y los satisfechos).
10. Caso de uso 10 de los no funcionales, número de negocios.

#### Versión 0.2.0

Considerando una restructuración del contenido del proyecto se ha determinado la limitación de el número de casos de uso a una cantidad más manejable y de contenido más genérico, a los cuales se les añadirán implementaciones deseables en cada una de las distintas aplicaciones del proyecto.

Los nuevos casos de uso del proyecto quedan listados a continuación:

1. Caso de Uso 1: Registro en la aplicación.
2. Caso de Uso 2: Modificación de Dueños.
3. Caso de Uso 3: Análisis de reseñas.
4. Caso de Uso 4: Añadir comentarios.
5. Caso de Uso 5: Creación de Ofertas.
6. Caso de Uso 6: Planificación de la ruta.
### Supuestos de gestión costes/tiempo

#### Versión 0.1.0
Dia 25/10/2022 hora 17:00h

**Supuestos:**

- La semana 40 h, suponemos que cada miembro de la empresa trabaja de forma equitativa 6h40 a la semana.
- No se trabaja en festivos y no hay guardias.
- No se empieza una iteración nueva en el mismo día que se acaba otra.
- El jefe cobra 40€/h es decir 1040€ al mes.
- El secretario 37€ es decir 962€ al mes.
- El resto 35€/h es decir 910€ al mes.
- No todos sabemos lo mismo y la repartición de tareas queda en manos del jefe.

#### Versión 0.2.1
Dia 03/11/2022

**Supuestos restructurados:**

- La semana 40 h, suponemos que cada miembro de la empresa trabaja de forma equitativa 6h40 a la semana.
- No se trabaja en festivos y no hay guardias.
- Se empieza una iteración nueva en el mismo día que se acaba otra.
- El jefe cobra 40€/h es decir 1040€ al mes.
- El secretario 37€ es decir 962€ al mes.
- El resto 35€/h es decir 910€ al mes.
- Todos sabemos lo mismo y el jefe es quien determina quien hace cada tarea.
### Modularizarían del proyecto

En cuanto al número de aplicaciones ha desarrollar para el proyecto se han presentado númerosas ideas y motivos, pero finalmente se ha llegando al consenso de que se desarrollaran dos aplicaciones.

Una aplicación centrada en las funcionalidades del servidor del proyecto, el cual gestionará y procesará los datos enviados por los clientes de forma que dichos datos sean validados correctamente o se les envíe la respuesta adecuada para cada petición.

Una aplicación dedicada a los clientes del proyecto, los Peregrinos. 

Se está desarrollando un mismo caso de uso con varias funcionalidades consistentes.

1. Registro en la aplicación
  - Peregrinos:
    - Introducción de datos del Usuario que serán enviados a servidor para su comprobación.
  - Servidor:
    - Gestión y procesamiento de la petición del cliente sobre el registro (diferenciando dueños de peregrinos).
2. Gestiones de datos de Perergrinos
  - Peregrinos:
    - Gestionar a nivel de cuenta personal datos, añadiendo, eliminando o modificando datos personales.
  - Servidor:
    - Gestionar que la modificación de los datos sea válida y esté dentro de los parámetros aceptados.
3. Análisis de reseñas
  - Cliente:
    - Acceso a páginas de reseñas creadas por los peregrinos y la capacidad de poner una nota en función de su opinión sobre la reseña y la creación de las mismas.
  - Servidor:
    - Gestionar y procesar la creación de nuevas páginas de reseñas y dar acceso a páginas solicitadas. 
4. Añadir comentarios
  - Cliente:
    - Capacidad para añadir comentarios sobre rutas realizadas u opiniones sobre los negocios visitados junto con un foro que permita a los peregrinos expresar sus opiniones entre ellos.
  - Servidor:
    - Procesar el foro de comentarios de la aplicación y mostrar comentarios de los peregrinos que hayan pasado por un filtro de censura (leve).
5. Visualización de ofertas
  - Cliente:
    - Capacidad de obtener y considerar ofertas por parte de los peregrinos en rutas concretas.
  - Servidor
    - Procesar y validar la creación y modificación de ofertas y mostrar dichas ofertas a los peregrinos en la pestaña de ofertas.
6. Planificación de la ruta
  - Cliente:
    - Capacidad de gestión de puntos de interés a visitar en un viaje, lo cual planificará la mejor ruta posible para el peregrino.
  - Servidor
    - Procesar los datos introducidos por el cliente, validar la ruta generada y mostrársela al usuario.
### Elaboración tablas de fase
A continuación la elaboración de las tablas de las aplicaciones y el proyecto en general:





<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl67
	{background:white;
	mso-pattern:black none;}
.xl68
	{color:#4472C4;
	font-weight:700;
	background:white;
	mso-pattern:black none;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



Req# | Objetivo
-- | --
RF. 1 | Registro en la   aplicación.
RF. 2 | Gestión de datos de   Peregrinos.
RF. 3 | Visualización de   Ofertas.
RF. 4 | Planificación de la   ruta.
RF. 5 | Añadir comentarios.
RF. 6 | Análisis de reseñas.

`Tabla 1: Requisitos funcionales`



</body>

</html>


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl68
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;}
.xl69
	{background:white;
	mso-pattern:black none;}
.xl70
	{color:#4472C4;
	font-weight:700;
	background:white;
	mso-pattern:black none;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



Req#   Servidor | CDU | Prioridad | Requisitos | Análisis | Diseño | Implementación | Pruebas
-- | -- | -- | -- | -- | -- | -- | --
RF. 1 | CDU.1 | 1 | 2 | 3 | 7 | 15 | 2
RF. 2 | CDU.2 | 2 | 2 | 2 | 4 | 13 | 2
RF. 3 | CDU.3 | 3 | 1 | 1 | 4 | 8 | 2
RF. 4 | CDU.4 | 4 | 1 | 3 | 4 | 12 | 3
RF. 5 | CDU.5 | 5 | 2 | 3 | 6 | 14 | 3
RF. 6 | CDU.6 | 6 | 1 | 1 | 2 | 4 | 1

`Tabla 2: Casos de uso,   prioridad y esfuerzo estimado por cada tarea del Servidor` 



</body>

</html>


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{text-align:center;
	border:.5pt solid windowtext;}
.xl67
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl68
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;}
.xl69
	{background:white;
	mso-pattern:black none;}
.xl70
	{color:#4472C4;
	font-weight:700;
	background:white;
	mso-pattern:black none;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



Req#   Cliente | CDU | Prioridad | Requisitos | Análisis | Diseño | Implementación | Pruebas
-- | -- | -- | -- | -- | -- | -- | --
RF. 1 | CDU.1 | 1 | 3 | 2 | 8 | 16 | 3
RF. 2 | CDU.2 | 2 | 3 | 4 | 7 | 14 | 4
RF. 3 | CDU.3 | 3 | 1 | 3 | 5 | 12 | 3
RF. 4 | CDU.4 | 4 | 2 | 3 | 5 | 13 | 4
RF. 5 | CDU.5 | 5 | 2 | 3 | 8 | 17 | 2
RF. 6 | CDU.6 | 6 | 1 | 1 | 3 | 6 | 1

`Tabla 2: Casos de uso, prioridad y esfuerzo estimado por cada tarea del Peregrino` 



</body>

</html>

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{background:white;
	mso-pattern:black none;}
.xl66
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;}
.xl67
	{font-weight:700;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;}
.xl68
	{text-align:center;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;}
.xl69
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;}
.xl70
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;}
.xl71
	{text-align:center;
	background:white;
	mso-pattern:black none;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



  | IT0 | IT1 | IT2 | IT3 | IT4 | IT5 | IT6 | IT7 | IT8 | IT9 | IT10 | IT11 | IT12 | ITF
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Coste € | 1000 | 2030 | 2400 | 1656 | 2400 | 1120 | 1728 | 1610 | 2025 | 2016 | 2400 | 630 | 864 | 2000
Tiempo Horas | 40 | 29 | 32 | 23 | 32 | 16 | 24 | 23 | 27 | 28 | 32 | 9 | 12 |  
Agenda Semana | 0 | 5 | 5 | 5 | 5 | 5 | 5 | 6 | 6 | 6 | 6 | 6 | 6 | 7



</body>

</html>


***

### Agenda del Proyecto

Todos los miembros del equipo poseemos las mismas cualidades, por tanto una Iteración se va a desarrollar de forma completa por una de las parejas del equipo y se va a desarrollar de forma concurrente junto con sus homólogo aplicado al servidor, siendo desarrollado por otro grupo del equipo.

De esta forma se podrá compactar el tiempo de desarrollo de las aplicaciones como si solo se estuviera desarrollando una, ajustando un tiempo más razonable y dentro del plazo y mientras dos equipos trabajan el otro descansa, las horas han sido repartidas de forma que todos los equipos trabajen y descansen de forma equitativa.

En función de las horas necesarias que requiere cada iteración, el número de personas que está trabajando en ella y la cantidad de horas que se trabaja cada día junto con que una iteración nueva comienza en un día nuevo, observamos que la duración de cada Iteración puede redondearse a dos días de trabajo por Iteración. Recordamos que se trabajan dos Iteraciones en paralelo en todo momento.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{text-align:center;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl67
	{text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
-->
</head>

<body link="#0563C1" vlink="#954F72">



Angela y Mario | IT1,5,7,11
-- | --
Dani y Rodri | IT2,4,8,10
Yolanda y Guille | IT3,6,9,12



</body>

</html>

### Asignación de Iteraciones a los Casos de Uso

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	border:.5pt solid windowtext;}
.xl64
	{text-align:left;
	border:.5pt solid windowtext;}
-->
</head>

<body link="#0563C1" vlink="#954F72">

IT# | CDU#
-- | --
IT1 | CDU 1 Servidor
IT2 | CDU 1 Peregrino
IT3 | CDU 2 Servidor
IT4 | CDU 2 Peregrino
IT5 | CDU 3 Servidor
IT6 | CDU 3 Peregrino
IT7 | CDU 4 Servidor
IT8 | CDU 4 Peregrino
IT9 | CDU 5 Servidor
IT10 | CDU 5 Peregrino
IT11 | CDU 6 Servidor
IT12 | CDU 6 Peregrino



</body>

</html>

##Control del versionado


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;}
.xl66
	{text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl67
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;}
.xl68
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl69
	{font-weight:700;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl70
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl71
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl72
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl73
	{vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl74
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl75
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl76
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl77
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl78
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl79
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl80
	{border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



IT | VERSIÓN | COMPONENTE | VERSIÓN | CLASES | VERSIÓN
-- | -- | -- | -- | -- | --
1 | 0.1.0 | C1 | 0.1.0 | Peticion_Log_Client | 0.1.0
  |   |   |   | Alamcenar_Peticion | 0.1.0
  |   |   |   | Procesar_Peticion | 0.1.0
  |   |   |   | Agente | 0.1.0
2 | 0.2.0 | C2 | 0.2.0 | Peticion_Reg_Peregrino | 0.1.0
  |   |   |   | Agente | 0.1.0
3 | 0.2.0 | C3 | 0.1.0 | Peticion_Access_Review | 0.1.0
  |   |   |   | Procesar_Peticion | 0.1.0
  |   |   |   | Almacenar_Peticion | 0.1.0
4 | 0.3.0 | C4 | 0.2.0 | Gestionar_Datos_peregrino | 0.1.0
  |   |   |   | Agente | 0.1.0
5 | 0.3.0 | C5 | 0.1.0 | Validacion_modificacion_ofertas | 0.1.0
  |   |   |   | Almacenar_peticion | 0.1.0
  |   |   |   | Procesar_peticion | 0.1.0
  |   |   |   | Agente | 0.1.0
6 | 0.3.0 | C6 | 0.1.0 | Ofertas_Peregrino | 0.1.0
  |   |   |   | Agente | 0.1.0
7 | 0.3.0 | C7 | 0.1.0 | Peticion_New_Ruta | 0.1.0
  |   |   |   | Almacenar_Ruta | 0.1.0
  |   |   |   | Procesar_Peticion | 0.1.0
  |   |   |   | Agente | 0.1.0
8 | 0.4.0 | C8 | 0.2.0 | Usuario | 0.1.0
  |   |   |   | Viaje | 0.1.0
  |   |   |   | Punto_Interes | 0.1.0
  |   |   |   | Agente | 0.1.0
9 | 0.5.0 | C9 | 0.2.0 | Aniadir_cometnario | 0.1.0
  |   |   |   | Gestionar_Comentarios | 0.1.0
  |   |   |   | Peticion_Comentario | 0.1.0
  |   |   |   | Procesar_Peticion | 0.1.0
  |   |   |   | Agente | 0.1.0
10 | 0.6.0 | C10 | 0.2.0 | Comentario | 0.1.0
  |   |   |   | Realiza_Comentario | 0.1.0
  |   |   |   | Procesar_Peticion | 0.1.0
  |   |   |   | Agente | 0.1.0
11 | 0.6.0 | C11 | 0.1.0 | Creacion_Reseñas | 0.1.0
  |   |   |   | Gestion_peticion | 0.1.0
  |   |   |   | Procesar_Peticion | 0.1.0
  |   |   |   | Agente | 0.1.0
12 | 0.9.0 | C12 | 0.1.0 | Analisis_de_reseñas | 0.1.0
  |   |   |   | Agente | 0.1.0



</body>

</html>




































































