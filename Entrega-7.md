## Fecha/tiempo : 26 – 29 de Enero

## Objetivo de la entrega:
* Obtener mensajes multimedia desde parse.com
* Mostrar imágenes con Picasso
* Mostrar videos
* Cargar videos

## Cambios en Modelo
1. Utilización clase de la API parse.com, ParseQuery: para poder hacer la query que nos devuelve los mensajes nuevos.

## Cambios en Interfaz/Diseño
* ViewImageActivity.java: permite visualizar el contenido del mensaje, llama al intent implícito de reproducción de video en el caso de que lo sea.
* Clase MessageAdapter.java y hereda ArrayAdapter, permite introducir un layout en un listview.
* Clase local ViewHolder, recoge los elementos visuales que se cargan en el MessageAdapter

## Aspecto:
![](https://github.com/migueldam91/Proyecto-Integrador/blob/a98dfb1764bdd4258f97f41aaaceaa4766486807/8.0.PNG)
## Error Log:

## Otros:
1. Se implementa la librería Picasso a través de gradle,permite visualizar un recurso de imagen online en un ImageView.