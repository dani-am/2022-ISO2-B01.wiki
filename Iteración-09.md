# Aplicación Peregrino:
La iteración 9 ha sido realizada por Yolanda y Guillermo. Según como dicta la planificación, el plazo de realización el 13 de diciembre.
Esta iteración hace referencia al quinto caso de Uso que implementa el poder hacer comentarios del usuario en la aplicación servidor. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos

Esta iteración cubre los requisitos de procesar el foro de comentarios de la aplicación y mostrar comentarios de los peregrinos que hayan pasado por un filtro de censura (leve).

`Diagrama de Requisitos Iteración 9:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## Análisis
A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación del Servidor tendremos un actor Servidor. Una Interfaz para procesar los comentarios de los peregrinos que acaban almacenándose, si el proceso tiene éxito, en la base de datos de la aplicación.

`Diagrama de Caso de Uso Iteración 9:`

![uso](https://user-images.githubusercontent.com/91546381/207992373-259d27a9-9172-4445-a56d-ac43705ba279.jpeg)

`Diagrama de Comunicación Iteración 9:`

![comunicacion](https://user-images.githubusercontent.com/91546381/207992390-46a83a7a-9bf0-4d96-a473-db127c838531.jpeg)

## Diseño
Al tratarse del Servidor tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Aniadir_comentario donde se almacena la información del comentario, después ese comentario pasa por un nivel leve de censura en la clase Gestionar_Comentarios, cuando se ha determinado que el comentario es correcto se envía la petición, la cual se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

`Diagrama de Clases Iteración 9:`

![WhatsApp Image 2022-12-16 at 01 27 10](https://user-images.githubusercontent.com/91546381/207994564-f534bfe1-0326-4da6-bc63-07cdd34dc487.jpeg)



