# Guías para realizar la contribución con los usuarios. 
### Te explico sobre las Branches principales. 

Actualmente, se cuenta con dos branches principales, Develop y main. 

* Main

Este branch es el principal y contiene el código estable, listo para producción. 

* Develop

Aquí vive el código en desarrollo. Es el espacio donde se agregan nuevas funcionalidades, se prueban cambios y se corrigen errores antes de pasar al branch Main.

### Pasos para clonar el Repositorio desde GitHub

* Ve a mi repositorio en GitHub: https://github.com/PJ-JARP/Sistema-Gesti-n-de-Tickets.git
* Haz clic en el botón verde Code y copia la URL HTTPS del repositorio.

* Abre NetBeans y sigue estos pasos:
1. Ve a Team > Git > Clone Repository.
1. Pega la URL copiada en el campo Repository URL.
1. Configura el directorio donde quieres guardar el proyecto localmente.
1. Haz clic en Finish para clonar el repositorio.

###  Pasos para crear una Nueva Branch

Desde GitHub:
1. Ve a la pestaña Code.
1. Haz clic en el botón desplegable que dice Main o Develop.
1. Escribe el nombre de tu nuevo branch (por ejemplo, feature-nueva-funcion) y haz clic en Create branch.

Desde NetBeans:
1. Una vez que el repositorio esté clonado, ve a Team > Git > Branch/Tag > Checkout.
1. Selecciona la opción Remote Tracking y busca tu nueva branch.
1. Haz clic en Finish para cambiarte a esa branch.

###  Hacer Cambios en tu Branch
1. Cuando realices cambios dentro de tu branch utiliza las funciones de Git de NetBeans.
1. Usa Team > Git > Commit en NetBeans para guardar los cambios localmente. Escribe un mensaje claro sobre qué has hecho (por ejemplo: "Agregada funcionalidad de descarga de CSV").

### Subir tu Branch a GitHub
1. Ve a Team > Git > Remote > Push en NetBeans.
1. Selecciona la branch que quieres subir y haz clic en Finish.
1. Una vez que haya realizado este push puedes ir a comprobar este commit en GitHub.

### Crear un Pull Request y Merge
Desde GitHub:
1. ve al repositorio y selecciona la branch desde el menú.
1. Haz clic en el botón Compare & pull request.
1. Escribe una descripción de los cambios que hiciste y envía el Pull Request.
1. Si todo está en orden y dan el visto bueno, se procede a un merge de esta branch creada por tí. 

