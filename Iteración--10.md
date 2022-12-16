# Aplicación cliente:
La iteración 10 ha sido realizada por Daniel y Rodrigo. Según como dicta la planificación, se realizó el 12 de diciembre.
Esta iteración hace referencia al quinto caso de Uso que implementa la capacidad para añadir comentarios sobre rutas realizadas u opiniones sobre los negocios visitados junto con un foro que permita a los peregrinos expresar sus opiniones entre ellos.

En cuanto al desarrollo de las fases de la iteración:
## Requisitos

Este Caso de Uso hace alusión a la capacidad para añadir comentarios sobre rutas realizadas u opiniones sobre los negocios visitados junto con un foro que permita a los peregrinos expresar sus opiniones entre ellos.

`Diagrama de Requisitos Iteración 10:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## Análisis

A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación Peregrino tendremos un actor Peregrino. Una Interfaz para procesar las peticiones de realizar comentarios que acaban almacenándose, si el proceso tiene éxito, en la base de datos de la aplicación.

`Diagrama de Caso de Uso Iteración 10:`

![10uso](https://user-images.githubusercontent.com/91546381/207990352-725805f5-253e-47b3-9d25-a660f611c8f1.jpeg)

`Diagrama de Comunicación Iteración 10:`

![10comunicacion](https://user-images.githubusercontent.com/91546381/207990378-f3766a78-f7c2-4c1d-8b2d-d7a422aaa254.jpeg)

## Diseño

Al tratarse del peregrino solamente tendremos la capa de Persistencia y la de Dominio. Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. En Dominio, tenemos una clase Comentario donde se almacena la información del comentario, la clase Realizar_Comentario que crea un nuevo comentario a partir de uno almacenado y finalmente la clase Procesar_Petición para enviarla, después esa petición se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar.

`Diagrama de Clases Iteración 10:`

![10clases](https://user-images.githubusercontent.com/91546381/207990360-26e60ec4-df91-4d95-ac46-a37a29d439be.jpeg)