# Forma en la cual puedan instalar el ambiente. 

## ¿Como instalar el ambiente de desarrollo?

Es recomendable tener instalado el SE Java 22.0.2: Ya instalado y configurado.

* Verifica la instalación con: java -version en la terminal.

![image](https://github.com/user-attachments/assets/8145d100-12ff-49fc-a86d-50ec341d3529)

* En caso de que no lo tengas, puedes instalarlo directamente desde este link: **https://www.oracle.com/java/technologies/javase/jdk22-archive-downloads.html**

* Es necesario tener NetBeans IDE 23: Ya instalado.
* En caso de que no lo tengas puedes descargarlo directamente desde este link: **https://netbeans.apache.org/front/main/download/nb23/**

* En caso de que tengas dudas para realizar la instalación y configuración de NetBeans te dejo un link del paso a paso con imágenes para realizar la instalación de una manera más intuitiva posible: https://www.grupocodesi.com/blog/instalar-netbeans.html

### Configuración del Ambiente
* Configurar JAVA_HOME y PATH:
* Configura la variable de entorno JAVA_HOME apuntando a la carpeta donde está instalado Java 22.0.2.
* Asegúrate de agregar JAVA_HOME/bin al PATH.


### Para ejecutar el proyecto es neceario tener GlassFish Server:

Este se descarga de manera automática como una opción dentro del IDE apache NetBeans; sin embargo, es posible descargarlo de manera manual: 

* Descarga: GlassFish Server 10 (recomendado para el proyecto): **https://glassfish.org/**.
* Instalación:
* Extrae el paquete descargado.
* Configura el servidor en NetBeans:
* Abre NetBeans > Tools > Servers > Add Server > GlassFish Server > Selecciona la ruta de instalación.
* Define el puerto (por defecto: 8080) y las credenciales de administrador.

## ¿Cómo ejecutar pruebas manualmente?

## ¿Como implementar la solución en producción en un ambiente local o en la nube como Heroku?