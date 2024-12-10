# Información sobre los requerimientos del sistema para la gestión y uso de sistema de gestión de tickets. 

### Servidores de aplicación, web, bases de datos, etc.

Servidor requeriro:

* GlassFish Server (versión recomendada: 6.x o superior).
* Compatible con Java EE 8 y Jakarta EE 9.
* Utilizado para desplegar el archivo WAR generado.

Servidor WEB

* servidor integrado con el IDE de NetBeans GlassFish 

Base de Datos:

* No se cuenta con base de datos, ya que los datos se almacenan en un archivo CSV.

### Paquetes adicionales.

* jakarta.servlet-api: Incluida en GlassFish para manejar las solicitudes HTTP.
* gson (Google Gson): Utilizada para convertir datos entre JSON y objetos Java.
* Versión recomendada: 2.8.9 o superior.
* Puede añadirse mediante Maven o manualmente al proyecto.

###  Versión de Java, etc.

Para la creación de este proyecto se utilizó el "Java Development Kit (JDK) 22.0.0". 

![image](https://github.com/user-attachments/assets/57f6fa10-9d99-4fb4-9095-b3f138663f88)





