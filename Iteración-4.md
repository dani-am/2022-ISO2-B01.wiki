# Aplicación del Peregrino:
La iteración 4 ha sido realizada por Daniel y Rodrigo. Según como dicta la planificación, el plazo de realización de la misma ha sido de dos días ( 30 de noviembre y 2 de diciembre).
Esta iteración hace referencia al tercer caso de Uso que implementa la gestión del usuario en la aplicación del peregrino. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos
El requisito al que alude este Caso de Uso es la gestión de los datos del peregrino. Gestionar a nivel de cuenta personal datos, añadiendo, eliminando o modificando datos personales.

`Diagrama de Requisitos Iteración 4:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## Análisis

A la hora de realizar este proceso necesitamos que anteriormente el peregrino se haya registrado para poder acceder a esta opción. 

`Diagrama de Caso de Uso Iteración 4:`

![4Usos](https://user-images.githubusercontent.com/91546381/207989565-5dbffd8b-b18d-4d76-a197-9a69f587223c.jpeg)


`Diagrama de Comunicación Iteración 4:`

![4Comunicación](https://user-images.githubusercontent.com/91546381/207989553-53e2ca47-a3fe-4410-9c51-1ed9a840c726.jpeg)

## Diseño

Al tratarse del dueño solamente tendremos la capa de Persistencia y la de Dominio. Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. En Dominio, tenemos una clase Gestionar_Datos_Peregrino donde se almacena la información de los datos personales de un peregrino registrado en la aplicación, después esa petición se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar.

`Diagrama de Clases Iteración 4:`

![4Clases](https://user-images.githubusercontent.com/91546381/207989548-4efd94ee-d830-4a0d-a1dd-f828e704b71d.jpeg)

