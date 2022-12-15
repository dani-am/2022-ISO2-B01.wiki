# Aplicación del servidor:
La iteración 7 ha sido realizada por Angela y Mario. Según como dicta la planificación, el plazo de realización se estructuró sin problemas el 6 de diciembre.
Esta iteración hace referencia al cuarto caso de Uso donde se gestionan los datos introducidos por el cliente, se validan la ruta generada y mostrársela al usuario.

En cuanto al desarrollo de las fases de la iteración 7:
## REQUISITOS
El requisito al que alude este Caso de Uso es el de hacer una gestión de datos de la ruta en la aplicación del servidor sea porque lo pida el usuario o haya una errata en los datos . 
El servidor por tanto tiene que implementar la funcionalidad de gestionar y procesar la información. 

_Diagrama de Requisitos Iteración 7:_

![image](https://user-images.githubusercontent.com/116233346/207972798-28d14018-34c4-4264-ac6d-e01d06889f13.png)


## ANÁLISIS
A la hora de realizar este proceso necesitamos que anteriormente el peregrino se haya registrado para poder acceder a esta opción.

_Diagrama de Caso de Uso Iteración 7:_

![image](https://user-images.githubusercontent.com/116233346/207972659-1c27433b-2386-494f-adc2-e478158414f7.png)

_Diagrama de Comunicación Iteración 7:_

![image](https://user-images.githubusercontent.com/116233346/207973215-fbe51dc8-3fc2-4c88-98ab-6c99da8b374e.png)
## DISEÑO
Al tratarse del dueño solamente tendremos la capa de Persistencia y la de Dominio. 
Dentro de la de Persistencia está el Agente que actuará como la Base de Datos de nuestra aplicación. 
En Dominio, tenemos una clase Validacion_modificacion_ofertas donde se almacena la información de la oferta, después esa petición se almacena y se procesa para ver su verificación. Si todo es correcto conectaríamos con el Agente para almacenar. 

_Diagrama de Clases Iteración 7:_

![image](https://user-images.githubusercontent.com/116233346/207973397-55641b0b-e811-4701-bbbd-ae2b4be06d15.png)
