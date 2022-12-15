# Aplicación Peregrino:
La iteración 9 ha sido realizada por Yolanda y Guillermo. Según como dicta la planificación, el plazo de realización el 13 de diciembre.
Esta iteración hace referencia al quinto caso de Uso que implementa el poder hacer comentarios del usuario en la aplicación servidor. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos
El requisito al que alude este Caso de Uso es el registro en la aplicación. 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar el cliente del cliente sobre el registro. 

`Diagrama de Requisitos Iteración 9:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## Análisis
A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación del peregrino tendremos un actor peregrino. Una Interfaz para procesar los comentarios de los peregrinos que acaban almacenándose, si el proceso tiene éxito, en la base de datos de las credenciales como nuevo usuario.

`Diagrama de Caso de Uso Iteración 9:`

![image](https://user-images.githubusercontent.com/116233346/207979826-4caf515d-c487-412a-83f5-12d936425408.png)

`Diagrama de Comunicación Iteración 9:`

![image](https://user-images.githubusercontent.com/116233346/207979868-4760a73e-697d-4628-9d8f-bc620625e402.png)
## Diseño
Al tratarse del peregrino solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Aniadir_comentario donde se almacena la información del comentario, después esa petición  se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

`Diagrama de Clases Iteración 9:`

![image](https://user-images.githubusercontent.com/116233346/207979988-2920d8e3-3ddc-4b42-8163-fb6c25c960c0.png)


