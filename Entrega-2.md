## Fecha/tiempo : 11 – 16 de Diciembre

## Objetivo de la entrega:
* Configuración del entorno Android Studio con las últimas actualizaciones del sdk de Android.
* Creación de plantilla de login y signup
* Plantilla MainActivity: hereda AppCompat para garantizar compatibilidad retroactiva, se implementa TabLayout para mostrar los fragments de la aplicación

## Cambios en Modelo

## Cambios en Interfaz/Diseño
* MainActivity: TabLayout
* Login Activity: RelativeLayout
1. dos editexts (usernameField y passwordField).
1. botón de logeo (loginButton)
*Signup Activity: 
1. tres editexts (usernameField,passwordField,emailField).
1. Botón de registro y de cancelar

Cada botón lanza un intent hacia la MainActivity, a este intent se le añaden dos flags; FLAG_ACTIVITY_CLEAR_TASK y Intent.FLAG_ACTIVITY_NEW_TASK, la primera de ellas sirve para limpiar la pila de actividades de la aplicación, y la segunda inicializa una tarea, es decir, pone en primer lugar de la misma pila la actividad Main.

## Aspecto:

## Error Log:
## Otros:
rdField). **Botón de registro y de cancelar