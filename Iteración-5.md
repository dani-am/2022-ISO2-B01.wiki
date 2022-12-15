# Aplicación del servidor:
La iteración 5 ha sido realizada por Angela y Mario. Según como dicta la planificación, el plazo de realización se estructuró sin problemas del día 4 al 6 de diciembre.
Esta iteración hace referencia al tercer caso de Uso donde se gestionan las ofertas.

En cuanto al desarrollo de las fases de la iteración 5:
## Requisitos
El requisito al que alude este Caso de Uso es el de hacer una gestión de datos en la aplicación del servidor sea porque lo pida el usuario o haya una errata en los datos . 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar la información. 

`Diagrama de Requisitos Iteración 5:`

![image](https://user-images.githubusercontent.com/91559952/204878503-a366150d-3d5f-41d4-8ba7-1ceb49331b4a.png)



## Análisis
A la hora de realizar este proceso necesitamos que anteriormente el peregrino se haya registrado para poder acceder a esta opción.

`Diagrama de Caso de Uso Iteración 5:`

![image](https://user-images.githubusercontent.com/116233346/207756579-d3911f99-c761-485a-bf4e-63e73bb299be.png)

`Diagrama de Comunicación Iteración 5:`

![image](https://user-images.githubusercontent.com/116233346/207756838-5abe56a0-ecb3-4dd8-99bb-bac8325ae7a8.png)

## Diseño
Al tratarse del dueño solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Validacion_modificacion_ofertas donde se almacena la información de la oferta, después esa petición se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

`Diagrama de Clases Iteración 5:`

![image](https://user-images.githubusercontent.com/116233346/207756929-4f401555-dcc1-4948-bb0b-654b8639f8dc.png)
