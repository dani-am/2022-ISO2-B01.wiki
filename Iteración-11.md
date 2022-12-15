# Aplicación Servidor:
La iteración 11 ha sido realizada por Mario y Ángela. Según como dicta la planificación, se completó esta tarea el 10 de diciembre.
Esta iteración hace referencia al sexto caso de Uso que implementa las nuevas páginas de reseñas en la aplicación servidor. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos
El requisito al que alude este Caso de Uso es de las reseñas en la aplicación. 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar la petición del cliente sobre el registro. 

`Diagrama de Requisitos Iteración 11:`

![image](https://user-images.githubusercontent.com/116233346/207981514-d674d458-e85a-4358-adf0-c6ea3063392f.png)
## Análisis
A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación Servidor tendremos un actor Servidor. Una Interfaz para procesar las peticiones de registro de los peregrinos que acaban almacenándose, si el proceso tiene éxito, en la base de datos de las credenciales como nuevo usuario.

`Diagrama de Caso de Uso Iteración 11:`

![image](https://user-images.githubusercontent.com/116233346/207981408-bb11a4ee-dca8-476e-b100-1336ad3e623e.png)

_Diagrama de Comunicación Iteración 11:_

![image](https://user-images.githubusercontent.com/116233346/207981635-b8acb043-52c3-4e65-a0a2-599a0d417f26.png)

## DISEÑO
Al tratarse del Servidor solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos un conjunto de clases donde se almacena la información de la nueva reseña, después esa petición  se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

_Diagrama de Clases Iteración 11:_

![image](https://user-images.githubusercontent.com/116233346/207981770-1e21b5d7-5ee4-4f87-a800-a72150afd61c.png)


