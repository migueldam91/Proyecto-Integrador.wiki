## Fecha/tiempo : 20 – 26 de Enero

## Objetivo de la entrega:
* Envío de archivos multimedia entre usuarios a través de parse.com
* Reducción de tamaño de ficheros multimedia.

## Cambios en Modelo
1. Clase MessageAdapter.java, hereda de la clase Parse para poder ser enviado,
se incluye: a.	Los ids destinatarios
b.	El nombre del archivo
c.	El tipo de archivo, una imagen o video.
d.	El id del remitente
e.	El nombre del usuario remitente.
2. RecipientActivity.java: filtra el tipo de fichero(foto,video) que se va a subir a Parse. La clasificación queda recogida en la clase ParseConstants.java
3. FileHelper.java: permite transformar el fichero multimedia(foto,video) a bytes, y reducirlo para una transferencia más ligera.


## Cambios en Interfaz/Diseño
* RecipientActivity, hija MainActivity con orientación vertical.
1. ListView, carga la lista de amigos
2. Menú item dinámico en función de si hay destinatarios seleccionados
*Signup Activity: 

## Aspecto:

## Error Log:

## Otros:
1. Se implementa la librería Commons-io a través de gradle.