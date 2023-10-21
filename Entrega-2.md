# Diagrama de casos de uso
![funcionalidades](https://github.com/GonzaloMolina/Bistro_doc/assets/37744612/4dcbcb96-4f1b-46dc-8059-74cb720a2a6c)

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
  * Gestion de solicitudes
    > * **Ver una solicitud en especifico** 
    > * **Listar las solicitudes realizadas**  _(modificado)_
    > * **Eliminar una solicitud realizada**
    > * **Crear una solicitud** _(nuevo)_


* ## Modificado
  * > * _se modifica la forma en la que se presenta la informacion en el paso de seleccion de acompañamiento de un plato haciendo que sea mas visual para el usuario sus interacciones_
    > * _se modifica la forma en la que se presenta la informacion en el ultimo paso de la creacion de una orden dandole para darle mas control al usuario en caso de haber cometido un error_
    > * _el feed de las solicitudes realizadas por el usuario presenta en lugar de un icono un texto que describe el estado de la solicitud_

* ## Nuevo
  * Gestion de Solicitudes
    > * **Creacion de solicitudes**
  * Gestion de Mesas
    > * **boton de liberar la mesa**

***
# Fucionalidades en Detalle

* ### Crear una solicitud
    * El empleado una vez en la pantalla de creacion de solicitud
    * Debe de llenar el campo Asunto con la causa de la solicitud
    * Acontinuacion el usuario debe completar una campo que representa el cuerpo del menasaje
    * Una vez finalizado el cuerpo el usuario presiona el boton de enviar para que se envie la solicitud
    * El boton dispara la request a la API
    * La API recibe la request del Frontend
    * Se verifican las credenciales del empleado
    * Una vez verificadas las credenciales se crea la solicitud y se envia una respuesta de success
    * El Frontend recibe la respuesta y redirecciona al usuario a la pagina donde se muestran las solicitudes


* ### Liberar una mesa
    * Una vez que la mesa a Liberada por el cliente y el usuario debe de clickear en el boton liberar mesa
    * El boton dispara la request a la API
    * La API recibe la request del Frontend
    * Se verifican las credenciales del empleado
    * Una vez verificadas las credenciales
    * Se actualiza de la mesa el colaborador orden y la orden(anterior) queda persistida
    * se envia una respuesta de success
    * El Frontend recibe la respuesta y actualiza la mesa para que se le informe al usuario que la mesa no tiene una orden asociada

