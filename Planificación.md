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

![Tabla1_Requisitos funcionales](https://user-images.githubusercontent.com/91546381/204329385-b0756ceb-db63-4a79-bfff-3f88edb687e7.JPG)
![Tabla2_Casos de Uso_Cliente](https://user-images.githubusercontent.com/91546381/204329410-f47adbca-70d1-4a53-a715-6961859ed50c.JPG)
![Tabla2_Casos de Uso_Servidor](https://user-images.githubusercontent.com/91546381/204329423-e8ca9d32-4f7e-490c-83c1-a57e07736d7e.JPG)
![Tabla3](https://user-images.githubusercontent.com/91546381/204337779-25acbc20-d36f-4725-92ef-31515396a176.JPG)

***

### Agenda del Proyecto

Todos los miembros del equipo poseemos las mismas cualidades, por tanto una Iteración se va a desarrollar de forma completa por una de las parejas del equipo y se va a desarrollar de forma concurrente junto con sus homólogo aplicado al servidor, siendo desarrollado por otro grupo del equipo.

De esta forma se podrá compactar el tiempo de desarrollo de las aplicaciones como si solo se estuviera desarrollando una, ajustando un tiempo más razonable y dentro del plazo y mientras dos equipos trabajan el otro descansa, las horas han sido repartidas de forma que todos los equipos trabajen y descansen de forma equitativa.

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
<style>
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
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Angela y Mario | IT1,5,7,11
-- | --
Dani y Rodri | IT2,4,8,10
Yolanda y Guille | IT3,6,9,12



</body>

</html>


## Iteración 1



