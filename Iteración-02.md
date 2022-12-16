# Aplicación cliente:
La iteración 2 ha sido realizada por Daniel y Rodrigo. Según como dicta la planificación, el plazo de realización de la misma ha sido de dos días (29 y 30 de noviembre).
Esta iteración hace referencia al primer caso de Uso que implementa el registro del usuario en la aplicación peregrino. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos
El requisito al que alude este Caso de Uso es el registro en la aplicación.
El cliente tiene que proporcionar una petición al servidor a través de la cual envía sus datos personales.

`Diagrama de Requisitos Iteración 2:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## Análisis

A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación Peregrino tendremos un actor Usuario. Una Interfaz para procesar los envíos de peticiones de registro de los peregrinos que acaban almacenándose, si el proceso servidor tiene éxito, en la base de datos de las credenciales como nuevo usuario.

`Diagrama de Caso de Uso Iteración 2:`

![2Caso de uso](https://user-images.githubusercontent.com/91546381/207989164-cf3ca3e5-a8a9-455d-a7e7-d49d97ea6c11.jpeg)

`Diagrama de Comunicación Iteración 2:`

![2Comunicación](https://user-images.githubusercontent.com/91546381/207989198-bd03f928-3d68-42df-a1fd-ed3a8106b50a.jpeg)

## Diseño

Al tratarse del Peregrino solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Petición_Reg_Peregrino donde se almacena la información de registro del nuevo usuario, después esa petición se envía al Servidor para que este procese dichos datos. Si todo es correcto conectaríamos con el Agente para almacenar. 

`Diagrama de Clases Iteración 2:`

![2Caso de interacción](https://user-images.githubusercontent.com/91546381/207989171-7e1f9052-e1b6-4148-8de6-15462f0042f0.jpeg)
