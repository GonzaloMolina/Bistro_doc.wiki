# Diagrama de casos de uso

![funcionalidades(1)](https://github.com/GonzaloMolina/Bistro_doc/assets/37744612/578a8a72-dbb6-416e-8bfb-c1d17ec40500)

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

* ## Nuevo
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

***
# Fucionalidades en Detalle

* ### Crear un empleado
    * El admin una vez en la pantalla de creacion de empleado 
    * El admin una vez que halla completado los campos el boton de registro de empleado sera clickeable
    * Al clickearlo se envia una request POST a la API
    * Una vez verificado los valores del body se crea una instancia de Mozo que sera persistida
    * Se envia la respuesta al front de que el empleado ha sido creado
    * El admin vuelve al listado de empleados donde puede buscar al empleado

* ### Crear una mesa
    * El admin una vez en la pantalla de creacion de mesa
    * El admin una vez que halla completado los campos el boton de creacion de mesa sera clickeable
    * Al clickearlo se envia una request POST a la API
    * Una vez verificado los valores del body se crea una instancia de Mesa que sera persistida
    * Se envia la respuesta al front de que la mesa ha sido creado
    * El admin vuelve al listado de mesas donde puede visualizar sus cambios

* ### Eliminar un empleado
    * El admin una vez en la pantalla de vista de un empleado clickea el boton eliminar empleado
    * Al clickearlo se envia una request DELEET a la API
    * la API verifica la informacion y elimina al empleado
    * se envia una respuesta al front de que hacido eliminado

* ### Eliminar una mesa
    * El admin una vez en la pantalla de vista de una mesa
    * Al clickearlo se envia una request DELEET a la API
    * la API verifica la informacion y elimina la mesa
    * se envia una respuesta al front de que hacido eliminado