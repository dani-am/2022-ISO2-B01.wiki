# Aplicación cliente:
La iteración 12 ha sido realizada por Yolanda y Guillermo. Según como dicta la planificación, se realizó el 14 de diciembre.
Esta iteración hace referencia al sexto caso de Uso que implementa las reseñas que pueda puntuar,crear o modificiar el usuario en la aplicación peregrino. 

En cuanto al desarrollo de las fases de la iteración:
## Requisitos
El requisito al que alude este Caso de Uso es el registro en la aplicación.
El cliente tiene que proporcionar una petición al servidor a través de la cual envía sus datos personales.

`Diagrama de Requisitos Iteración 12:`

![image](https://user-images.githubusercontent.com/116233346/207982859-e9da10ae-bc8a-4296-9946-50f5ab5ac01a.png)

## Análisis
Para que el usuario pueda acceder a estas implementaciones deberá haberse registrado como peregrino primero.

`Diagrama de Caso de Uso Iteración 12:`

![image](https://user-images.githubusercontent.com/116233346/207983289-012e6bcb-1dd3-4f1a-9220-61ee7f633ffb.png)


`Diagrama de Comunicación Iteración 12:`

![image](https://user-images.githubusercontent.com/116233346/207983325-015ff83e-9cba-4d26-b811-a00a07d93fde.png)


## Diseño
Al tratarse del cliente solamente tendremos la capa de Persistencia y la de Dominio. Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. En Dominio, tenemos una clase donde se almacena la información de la nueva reseña, después esa petición se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar.

`Diagrama de Clases Iteración 12:`
![image](https://user-images.githubusercontent.com/116233346/207983459-928f8f48-e577-4e51-8c72-135c964a0141.png)
