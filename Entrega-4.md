# Diagrama de casos de uso
![funcionalidades-Página-1 drawio](https://github.com/GonzaloMolina/Bistro_doc/assets/37744612/cfb7ee78-cea3-40fb-808d-2dde5830a705)


***
# Detalles
* ## Sin cambios
  * gestion de una orden
    > * **Crear una orden para una de las mesas asignadas**
    > * **Ver la orden de una mesa asignada**
    > * **Eliminar la orden de una mesa asignada**
    > * **Update una orden de una mesa asignada**
  * Ver mesas Asignadas
    > * **Ver mesas asignadas**
    > * **Ver una mesa en especifico**
  * Gestion de solicitudes
    > * **Ver una solicitud en especifico** 
    > * **Listar las solicitudes realizadas**
    > * **Eliminar una solicitud realizada**
    > * **Crear una solicitud**
    * LogIn para admin
    * Manejo de los empleados por parte del ADMIN
    > * **Creacion de un empleado** 
    > * **ver los datos de un empleado** 
    > * **Eliminacion de un empleado** 
    * Manejo de las mesas por parte del ADMIN
    > * **Creacion de una mesa** 
    > * **ver los datos de una mesa** 
    > * **Eliminar una mesa** 
    * Ateracion de los estados de una solicitud por parte del ADMIN
    * Ver el estado contable de los ingresos

* ## Nuevo
   * Manejo del Menu(ADMIN)
    > * ** ver los consumibles que conforman el menu
    > * ** crear plato
    > * ** crear bebida
    > * ** eliminar consumible

***
# Fucionalidades en Detalle

* ### Ver los consumibles que conforman el menu
    * El admin una vez en la pantalla de inicio
    * puede ir a la seccion del menu mediante el menu lateral o utilizando las cartas que menciona al menu
    * el administrador vera que cuenta con un campo para hacer filtrados por nombre de entre los consumibles
    * a continuacion se listan los platos y bebidas que conforman el menu
   
* ### Crear un Plato
    * El admin una vez en la pantalla del menu clickea en el boton crear consumible
    * El admin vera un formulario de creacion de plato
    * Una vez completados los campos adecuadamente el admin al clickear el boton crear plato iniciara el proceso de creacion del plato
    * Con el clickeo del boton se genera una request al backend que verificara al administrador y crea al plato con la informacion pasada
    * Al completarse el proceso de creacion se envia una respuesta al administrador que contiene la informacion actualizada
    * Al recibir la respuesta de que se completo el proceso de creacion se notifica al administrador que el resultado fue exitoso(de no serlo se notifica de que fallo)

* ### Crear una Bebida
    * El admin una vez en la pantalla del menu clickea en el boton crear consumible
    * El admin vera que para ir al formulario de creacion de bebidas debe clickear en el boton crear
    * El admin vera un formulario de creacion de una bebida
    * Una vez completados los campos adecuadamente el admin al clickear el boton crear bebida iniciara el proceso de creacion de la misma
    * Con el clickeo del boton se genera una request al backend que verificara al administrador y crea la bebida con la informacion pasada
    * Al completarse el proceso de creacion se envia una respuesta al administrador que contiene la informacion actualizada
    * Al recibir la respuesta de que se completo el proceso de creacion se notifica al administrador que el resultado fue exitoso(de no serlo se notifica de que fallo)

* ### Eliminar un consumible
    * El admin una vez en la pantalla de inicio
    * Puede ir a la seccion del menu mediante el menu lateral o utilizando las cartas que menciona al menu
    * El administrador vera que cuenta con un campo para hacer filtrados por nombre de entre los consumibles
    * A continuacion se listan los platos y bebidas que conforman el menu
    * Cada linea cuenta con un boton de eliminar que al clickearlo
    * Dispara una request al backend para eliminar el consumible
    * Al finalizar el proceso de eliminacion se le envia al admin la version actualizada del menu
    * Al recibir la respuesta del backend la vista renderiza la version actualizada del menu



# MER
![TTIP-MER](https://github.com/GonzaloMolina/Bistro_doc/assets/37744612/73b3d2ea-90ef-4adc-b7c1-db509b5cb947)
# DEMO
https://drive.google.com/file/d/1h0XC5MXkeDHX0HAHPMBF1gsqcHjUpN4w/view?usp=sharing
