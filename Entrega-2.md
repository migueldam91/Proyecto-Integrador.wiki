## Fecha/tiempo : 22 de Diciembre – 8 de Enero

## Objetivo de la entrega:
* Primera conexión con el backend de nuestro proyecto.
* Una BBDD integrada en la nube que funcionará con Parse.com

## Cambios en Modelo
* Modificación el build.gradle, y añadir todo lo necesario en el androidManifest.xml; Application Id y Keys
* Tratamiento con objetos ParseUser para signingup y logging in de usuarios, establecer sesiones entre usuarios y Parse.com , y desconexión con el Backend
* Nueva clase Java: ChatAndGoApplication.java: hereda de Application, así,la instancia que hacemos a Parse es dependiente de la aplicación y no de una de las actividades.

## Cambios en Interfaz/Diseño
* Menú Item para desconexión
* Barra de progreso para aumentar la usabilidad de la aplicación, informa al usuario que se está realizando la operación.
* Comprobación de errores en Signup y Login y advertencia por Dialog.
 - Campos vacíos
 - Email incorrectos: al menos arroba y extensión


*Signup Activity: 

## Aspecto:
https://github.com/migueldam91/Proyecto-Integrador/blob/master/logoutImagen.png
https://github.com/migueldam91/Proyecto-Integrador/blob/master/errorImagen.png




## Error Log:
## Otros:
rdField). **Botón de registro y de cancelar