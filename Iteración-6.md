# Aplicación del peregrino:
La iteración 6 ha sido realizada por Yolanda y Guillermo. Según como dicta la planificación, el plazo de realización el 4 de Diciembre y su modificación debido el 13 de diciembre.
Esta iteración hace referencia al tercer caso de Uso donde se implementa la solicitud de ofertas en la aplicación del cliente. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos
El requisito al que alude este Caso de Uso es la solicitud de ofertas en la aplicación. 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar la petición del cliente sobre el registro. 

`Diagrama de Requisitos Iteración 6:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)

## Análisis
A la hora de realizar estos diagramas al ser una iteración dirigida a la aplicación del peregrino tendremos un actor Peregrino. Una Interfaz para procesar las solicitudes de los peregrinos que acaban almacenándose, si el proceso tiene éxito, en la base de datos de las credenciales como nuevo usuario.

`Diagrama de Caso de Uso Iteración 6:`

![image](https://user-images.githubusercontent.com/116233346/207969833-08cddb95-3dd9-429b-bc1a-01f53daef769.png)

`Diagrama de Comunicación Iteración 6:`

![image](https://user-images.githubusercontent.com/116233346/207969878-fa9f0f8d-a4d5-4b18-a39f-105a866081e0.png)

## DISEÑO
Al tratarse del peregrino solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Ofertas_Peregrino donde se almacena la información de la oferta que el usuario ha solicitado, después esa petición  se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

_Diagrama de Clases Iteración 6:_

![image](https://user-images.githubusercontent.com/116233346/207970149-c583a1d6-54a1-4949-aaef-2d4632199ebd.png)



