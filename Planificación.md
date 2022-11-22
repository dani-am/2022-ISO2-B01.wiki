## Iteración 0
### Elicitación de requisitos
#### Versión 0.1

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

#### Versión 0.2

Considerando una restructuración del contenido del proyecto se ha determinado la limitación de el número de casos de uso a una cantidad más manejable y de contenido más genérico, a los cuales se les añadirán implementaciones deseables en cada una de las distintas aplicaciones del proyecto.

Los nuevos casos de uso del proyecto quedan listados a continuación:

1. Caso de Uso 1: Registro en la aplicación.
2. Caso de Uso 2: Modificación de Dueños.
3. Caso de Uso 3: Análisis de reseñas.
4. Caso de Uso 4: Añadir comentarios.
5. Caso de Uso 5: Creación de Ofertas.
6. Caso de Uso 6: Planificación de la ruta.
### Supuestos de gestión costes/tiempo

#### Versión 0.1
Dia 25/10/2022 hora 17:00h

**Supuestos:**

- La semana 40 h, suponemos que cada miembro de la empresa trabaja de forma equitativa 6h40 a la semana.
- No se trabaja en festivos y no hay guardias.
- No se empieza una iteración nueva en el mismo día que se acaba otra.
- El jefe cobra 40€/h es decir 1040€ al mes.
- El secretario 37€ es decir 962€ al mes.
- El resto 35€/h es decir 910€ al mes.
- No todos sabemos lo mismo y la repartición de tareas queda en manos del jefe.

#### Versión 0.2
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

Una aplicación dedicada a los clientes del proyecto, los dueños y peregrinos. Se considera que ambos usuarios son muy parecidos a nivel de estructuración de datos y de envío de peticiones, difiriendo en las funcionalidades que ejecutan cada uno.

Se está desarrollando un mismo caso de uso con varias funcionalidades consistentes.

1. Registro en la aplicación
  - Dueños y peregrinos:
    - Determinar antes del registro si se es peregrino o dueño, de esta forma se podrá usar la misma cuenta tanto para gestionar una cuenta de dueño como de peregrino.
  - Servidor:
    - Gestión y procesamiento de la petición del cliente sobre el registro (diferenciando dueños de peregrinos).
2. Modificación de datos
  - Dueños y peregrinos:
    - Gestionar a nivel de cuenta personal datos, añadiendo, eliminando o modificando datos personales. Y en caso de dueños, añadimos la modificación de los negocios.
  - Servidor:
    - Gestionar que la modificación de los datos sea válida y esté dentro de los parámetros aceptados.
3. Análisis de reseñas
  - Dueños y peregrinos:
    - Acceso a páginas de reseñas creadas por los peregrinos y la capacidad de poner una nota en función de su opinión sobre la reseña y la creación de las mismas.
  - Servidor:
    - Gestionar y procesar la creación de nuevas páginas de reseñas y dar acceso a páginas solicitadas. 
4. Añadir comentarios
  - Dueños y peregrinos:
    - Capacidad para añadir comentarios sobre rutas realizadas u opiniones sobre los negocios visitados junto con un foro que permita a los peregrinos expresar sus opiniones entre ellos.
  - Servidor:
    - Procesar el foro de comentarios de la aplicación y mostrar comentarios de los peregrinos que hayan pasado por un filtro de censura (leve).
5. Creación de ofertas
  - Dueños y peregrinos
    - Capacidad de crear, modificar y añadir ofertas por parte de los dueños para los peregrinos en rutas concretas.
  - Servidor
    - Procesar y validar la creación y modificación de ofertas y mostrar dichas ofertas a los peregrinos en la pestaña de ofertas.
6. Planificación de la ruta
  - Dueños y peregrinos
    - Capacidad de gestión de puntos de interés a visitar en un viaje, lo cual planificará la mejor ruta posible para el peregrino.
  - Servidor
    - Procesar los datos introducidos por el cliente, validar la ruta generada y mostrársela al usuario.
### Elaboración tablas de fase
A continuación la elaboración de las tablas de las aplicaciones y el proyecto en general:

![Tabla1_Requisitos funcionales](https://user-images.githubusercontent.com/91546381/201991184-9f820bf1-84b7-4c5a-a361-8568f396635f.JPG)
![Tabla2_Casos de Uso_Cliente](https://user-images.githubusercontent.com/91546381/203129204-cf63e560-1b3b-476b-8204-1d226df55d97.JPG)
![Tabla2_Casos de Uso_Servidor](https://user-images.githubusercontent.com/91546381/203129254-67ebe1a0-90b5-4d17-93b1-294fc71e48ba.JPG)
![Tabla3](https://user-images.githubusercontent.com/91546381/201991250-d55c60cb-04f8-4944-baba-344bc84e1d42.JPG)

***


## Iteración 1
