# Diagrama de casos de uso
![funcionalidades drawio(1)](https://github.com/GonzaloMolina/Bistro_doc/assets/37744612/4aa8b1c8-db32-48bc-bf38-39ba2d1a616c)

***
# Detalles
* ## Sin cambios
  * gestion de una orden
    > * **Crear una orden para una de las mesas asignadas** _(modificado)_
    > * **Ver la orden de una mesa asignada** _(modificado)_
    > * **Eliminar la orden de una mesa asignada**
    > * **Update una orden de una mesa asignada**
  * Ver mesas Asignadas
    > * **Ver mesas asignadas**
    > * **Ver una mesa en especifico**

* ## Modificado
  * creacion la orden de una mesa
    > * _se modifica la estructura de la creacion para que la misma sea lo mas sencilla posible para la comunicacion entre el front y el back_
  * ver la orden de una mesa
    > * _se modifica la forma en la que se muestra la orden de una mesa especifica_
* ## Nuevo
  * Gestion de Solicitudes
    > * **Creacion de solicitudes**
    > * **Obtencion de las solicitudes de un empleado**
    > * **Obtencion de la solicitud de un empleado**
    > * **eliminacion de una solicitud de un empleado**
  * LogIn
***
# Fucionalidades en Detalle

* ### Crear una orden para una de las mesas asignadas
    * El empleado debe de seleccionar una de las categorias del menu
    * Se vuelve visible los elementos de dicha categoria para el empleado
    * El empleado para continuar debe de clickear uno de los elementos
    * Una vez seleccionado el elemento se pasa a la seleccion de los acompaniamientos/salsas/cantidad
      * Si el seleccionado es un plato del tipo pasta se le mostrara al empleado las salsas que lo acompañan
      * Si el seleccionado es una bebida se podra seleccionar la cantidad del mismo con el uso de botones
      * Para los elementos restantes del menu se pueden seleccionar el acompañamiento que se muestran
    * En el siguiente paso el empleado puede ver el estado de la orden que esta creando
    * El empleado puede crear la orden interactuando con un click
    * La API recibe la request del empleado
    * Se verifican las credenciales del empleado
    * Una vez verificadas las credenciales se crea la orden y se la asocia a la mesa

* ### Ver la orden de una de las mesas asignadas
    * Para ver la orden de una mesa el empleado clickea el boton "ver orden"
    * Que dispara una request a la API
    * Se verifica que el header contenga los datos correspondientes del empleado
    * Se responde con la orden relacionada a la mesa
    * Se carga el id de la orden que se desea ver
    * Se hace visible una tabla de tres columnas (Consumible/adicional/precio) con los elementos que componen la orden

* ### Eliminar la orden de una de las mesas asignadas
    * Para eliminar una orden desde la mesa(vista) se dispara un evento que realiza la request a la API
    * Se verifica que el header contenga los datos correspondientes del empleado
    * Se verifica la existencia de la orden
    * Se elimina la mesa

* ### Ver las mesas asignadas
    * Una vez realizado el logIn
    * La respuesta de la API contiene la informacion minima del empleado (id, nombre, apellido, mesasAsignadas, peticiones)
    * Ingresando al side menu aparecera un conjunto de secciciones
    * Seleccionando mesas
    * Se haran visibles las mesas asignadas

* ### Ver una mesas asignada
    * Una vez realizado el logIn
    * La respuesta de la API contiene la informacion minima del empleado (id, nombre, apellido, mesasAsignadas, peticiones)
    * Ingresando al side menu aparecera un conjunto de secciciones
    * Seleccionando mesas
    * Se haran visibles las mesas asignadas
    * al seleccionar una de ellas
    * se realizara una request a la API para obtener los datos restantes de la mesa
    * Se verifican los datos del empleado
    * Se verifica la existencia de la mesa
    * Se hacen visibles los detalles de la mesa

