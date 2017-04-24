**Modelo de datos**

El modelo de datos se ira modificando a medida que avancemos con el proyecto.
![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/modelo_de_datos.png)

**Flujo de estados de itinerario**

Al comenzar, el itinerario en redaccion se encuentra en estado pendiente de publicacion. Una vez ahi, el usuario tiene la opcion de publicarlo para que el mismo pase a "publicado". Sin embargo, tambien puede clickear "guardar" para que el itinerario creado pase a estar en "borrador", para ser publicado posteriormente. Estando en este estado, se lo puede publicar, y cualquiera de ellos que este en estado "publicado" o "borrador" puede ser eliminado pasando a "eliminado logicamente".

![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/FlujodeEstados_Itinerario.PNG)

**Flujo de paginas de crear itinerario**
Cuando el usuario ingresa al sitio lo hace en la pagina principal. Al presionar "crear itinerario" se lo puede dirigir por dos rutas diferentes. Si ya ha iniciado sesion se lo direcciona directamente a la pagina de creacion del itinerario, siempre teniendo la opcion de "Cancelar" o "Publicar" para volver a la pagina anterior actualizada. Si por el contrario aun no ha ingresado, debera iniciar sesion previamente en la pagina de ingreso. Al hacer click en ingresar podra acceder a la pagina de creacion del itinerario, y al cancelar volvera a la pagina de inicio. Estando en la pagina de creacion del itinerario, otra opcion que tiene el usuario es guardar el mismo para ser publicado posteriormente, con lo cual se lo dirigira a su perfil en el que figurara la lista de itinerarios en borrador.

![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/FlujodeP%C3%A1gina_crearitinerario.PNG)

