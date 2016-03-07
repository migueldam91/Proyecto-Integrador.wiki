## Fecha/tiempo : 26 – 29 de Enero

## Objetivo de la entrega:
* Obtener mensajes multimedia desde parse.com
* Mostrar imágenes con Picasso
* Mostrar videos
* Cargar videos

## Cambios en Modelo
1. Utilización clase de la API parse.com, ParseQuery: para poder hacer una query en nuestro backend. 
2. Visualización del archivo, y llamada al intent implícito en función del tipo de mensaje.



## Cambios en Interfaz/Diseño
* ViewImageActivity.java: permite mostrar el contenido del mensaje, tiene un temporizador que trás sus 10 segundos se borra el mensaje
* Clase MessageAdapter.java y hereda ArrayAdapter, permite introducir un layout en un listview.
* Clase local ViewHolder, recoge los elementos visuales que se cargan en el MessageAdapter

## Aspecto:

## Error Log:

## Otros:
1. Se implementa la librería Piccasso a través de gradle,permite visualizar un recurso de imagen online en un ImageView.