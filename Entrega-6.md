## Fecha/tiempo : 20 – 26 de Enero

## Objetivo de la entrega:
* Envío de archivos multimedia entre usuarios a través de parse.com
* Reducción de tamaño de ficheros multimedia.

## Cambios en Modelo
1. Clase MessageAdapter.java, hereda de la clase Parse para poder ser enviado,
se incluye: 
1. * Los ids destinatarios
1. * El nombre del archivo
1. * El tipo de archivo, una imagen o video.
1. * El id del remitente
1. * El nombre del usuario remitente.
2. RecipientActivity.java: filtra el tipo de fichero(foto,video) que se va a subir a Parse. La clasificación queda recogida en la clase ParseConstants.java
3. FileHelper.java: permite transformar el fichero multimedia(foto,video) a bytes, y reducirlo para una transferencia más ligera.
4. UtilSingleton.java


## Cambios en Interfaz/Diseño
* RecipientActivity, hija MainActivity con orientación vertical.
1. Diseño chocolate - se elige la paleta de colores de la aplicación. 
2. ListView, carga la lista de amigos
3. Menú item dinámico en función de si hay destinatarios seleccionados
*Signup Activity: 

## Aspecto:
![](https://github.com/migueldam91/Proyecto-Integrador/blob/master/6.0.2.PNG)
![](https://github.com/migueldam91/Proyecto-Integrador/blob/master/6.1.PNG)

## Otros:
1. Se implementa la librería Commons-io a través de gradle.