# Aplicación del peregrino:
La iteración 8 ha sido realizada por Daniel y Rodrigo. Según como dicta la planificación, el plazo de realización el 9 de Diciembre .
Esta iteración hace referencia al cuarto caso de Uso donde se implementa la solicitud de ruta en la aplicación del cliente. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos
El requisito al que alude este Caso de Uso es la solicitud de rutas en la aplicación. 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar la petición del cliente sobre el registro. 

`Diagrama de Requisitos Iteración 8:`

![image](https://user-images.githubusercontent.com/116233346/207976189-a5983f7c-045a-405f-8f65-3725a22536eb.png)

## Análisis
A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación del peregrino tendremos un actor Peregrino. Una Interfaz para procesar las solicitudes de los peregrinos que acaban almacenándose, si el proceso tiene éxito, en la base de datos de las credenciales como nuevo usuario.

`Diagrama de Caso de Uso Iteración 8:`

![image](https://user-images.githubusercontent.com/116233346/207986461-e7b9b1e4-8ed9-45a6-8ea7-0effda069837.png)


`Diagrama de Comunicación Iteración 8:`

![image](https://user-images.githubusercontent.com/116233346/207986371-2646fc8c-5427-47d8-a632-951b55489cfc.png)


## Diseño
Al tratarse del peregrino solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una tres clases donde se almacena la información de la oferta que el usuario ha solicitado, después esa petición  se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

`Diagrama de Clases Iteración 8:`

![image](https://user-images.githubusercontent.com/116233346/207976561-0c317e90-8465-4dc3-8798-8f91a512d2d6.png)

