# Aplicación del dueño:
La iteración 3 ha sido realizada por Yolanda y Guillermo. Según como dicta la planificación, el plazo de realización de la misma ha sido de dos días (2 y 3 de diciembre) aun que ha tenido pequeños cambios el dia 13 de diciembre debido a una confusión con los números en los casos de uso.
Esta iteración hace referencia al segundo caso de Uso donde se gestiona la modificación de datos sea correcta en la aplicación del servidor mediante una petición.

En cuanto al desarrollo de las fases de la iteración 3:
## Requisitos
El requisito al que alude este Caso de Uso es el de hacer una gestión de datos en la aplicación del servidor sea porque lo pida el usuario o haya una errata en los datos . 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar la petición del usuario sobre el registro. 

`Diagrama de Requisitos Iteración 3:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## ANÁLISIS
A la hora de realizar este proceso necesitamos que anteriormente el peregrino se haya registrado para poder acceder a esta opción.

_Diagrama de Caso de Uso Iteración 3:_

![image](https://user-images.githubusercontent.com/116233346/207749226-5fde8e3c-9f87-458f-a998-4d9f57640331.png)

_Diagrama de Comunicación Iteración 3:_

![image](https://user-images.githubusercontent.com/116233346/207749507-d63a4914-d14b-406c-a02b-92a775d17254.png)

## DISEÑO
Al tratarse del dueño solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Peticion_Access_Review donde se almacena la información de la  peticion de gestion, después esa petición se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

_Diagrama de Clases Iteración 3:_

![image](https://user-images.githubusercontent.com/116233346/207749663-2cffb12c-fabd-44b8-9cca-47c201bdbef2.png)





