**Modelo de datos**

El modelo de datos se ira modificando a medida que avancemos con el proyecto.
![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/modelo_de_datos.png)

**Flujo de estados de itinerario**

Al comenzar, el itinerario en redacción se encuentra en estado pendiente de publicación. Una vez ahí, el usuario tiene la opción de publicarlo para que el mismo pase a "publicado". Sin embargo, también puede clickear "guardar" para que el itinerario creado pase a estar en "borrador", para ser publicado posteriormente. Estando en borrador, se lo puede publicar, y cualquier itinerario "publicado" o "borrador" puede ser eliminado pasando a "eliminado logicamente".

![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/FlujodeEstados_Itinerario.PNG)

**Flujo de paginas de crear itinerario**
Cuando el usuario ingresa al sitio lo hace en la página principal. Al presionar "crear itinerario" se lo puede dirigir por dos rutas diferentes. Si ya ha iniciado sesián se lo direcciona directamente a la página de creación del itinerario, siempre teniendo la opción de "Cancelar" o "Publicar" para volver a la página anterior actualizada. Si por el contrario aún no ha ingresado, deberá iniciar sesión previamente en la página de ingreso. Al hacer click en ingresar podrá acceder a la página de creación del itinerario, y al cancelar volverá a la página de inicio. Estando en la página de creación del itinerario, otra opción que tiene el usuario es guardar el mismo para ser publicado posteriormente, con lo cual se lo dirigirá a su perfil en el que figurará la lista de itinerarios en borrador.

![](https://github.com/giocastagno/I.W._Delpuppo_Kopech_Castagno/blob/master/FlujodeP%C3%A1gina_crearitinerario.PNG)

