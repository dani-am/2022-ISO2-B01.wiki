# Aplicación Servidor:
La iteración 1 ha sido realizada por Yolanda y Guillermo. Según como dicta la planificación, el plazo de realización de la misma ha sido de dos días (29 y 30 de noviembre).
Esta iteración hace referencia al primer caso de Uso que implementa el regristro del usuario en la aplicación servidor. 

En cuanto al desarrollo de las fases de la iteración:
## REQUISITOS
El requisito al que alude este Caso de Uso es el registro en la aplicación. 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar la petición del cliente sobre el registro. 

_Diagrama de Requisitos Iteración 1:_

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## ANÁLISIS
A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación Servidor tendremos un actor Servidor. Una Interfaz para procesar las peticiones de registro de los peregrinos que acaban almacenándose, si el proceso tiene éxito, en la base de datos de las credenciales como nuevo usuario.

_Diagrama de Caso de Uso Iteración 1:_

![image](https://user-images.githubusercontent.com/91559952/204880252-0d66314a-60f4-4a61-9f8f-7808371b259c.png)

_Diagrama de Comunicación Iteración 1:_

![image](https://user-images.githubusercontent.com/91559952/204880388-8a321c6b-e3ea-4571-976f-777414a69c35.png)

## DISEÑO
Al tratarse del Servidor solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Petición donde se almacena la información de registro del nuevo usuario, después esa petición  se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

_Diagrama de Clases Iteración 1:_

![image](https://user-images.githubusercontent.com/91559952/204881513-48cd2f76-88a6-4703-93c7-fc2d476f00b3.png)



