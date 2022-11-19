## Iteración 0
### Elicitación de requisitos
### Asignación de casos de uso
### Supuestos de gestión costes/tiempo
### Modularizarían del proyecto
Se ha decidido hacer dos aplicaciones, una para el servidor y otra para dueños y peregrinos (Estamos haciendo un mismo caso de uso con varias funcionalidades consistentes)...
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

***


## Iteración 1
