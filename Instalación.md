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

Preparar el ambiente local:

* Asegúrate de que el servidor GlassFish esté corriendo en tu máquina.
Nos vamos a nuestra aplicación alojada en nuestro IDE de NetBeans.
Abrimos nuestro archivo index.html. 

![image](https://github.com/user-attachments/assets/eb289d8e-b444-446a-877c-6aee144f04d1)

Damos click en RUN project. 

![image](https://github.com/user-attachments/assets/f65eb9cd-a19a-42ba-a9a9-76366728f40c)

Se nos abrirá una ventana de nuestro Browser con el link: http://localhost:8080/test_netbeans_serverglassfish/index.html

![image](https://github.com/user-attachments/assets/d4c8bc85-501c-4230-a81b-e8d7ebd90c80)

Llenamos nuestros ticket

![image](https://github.com/user-attachments/assets/a39fec40-7887-48b2-b1f7-4eb59ed32dae)

Si nos vamos a la sección de Dashboard:

* Confirma que las métricas se actualizan:
* Tickets "Abiertos".
* Tickets "En Progreso".
* Verifica que las actividades recientes correspondan a las acciones realizadas.

![image](https://github.com/user-attachments/assets/d5e19725-2a5f-4ac8-8b33-0825bdd0f419)

Para descargar el reporte de ticket´s creados 

* Dentro del Dashboard, haz clic en "Descargar Reporte".
* Asegúrate de que el archivo tickets.csv se descargue.
* Ábrelo en un editor de texto o Excel para confirmar que los datos coinciden con los tickets.

![image](https://github.com/user-attachments/assets/802d1dcc-fe3b-4405-9730-9535d021f06b)

![image](https://github.com/user-attachments/assets/6543e08a-771f-4079-8376-2a9a1fe404b0)


## ¿Como implementar la solución en producción en un ambiente local o en la nube como Heroku?

### En un ambiente local
Requisitos previos:

* Instalación de GlassFish en el ambiente local.
* Archivo WAR generado desde NetBeans o Maven.
* Pasos de implementación:

* Inicia el servidor GlassFish.
* Despliega el archivo WAR:
* Accede al panel de administración de GlassFish en http://localhost:4848/.
* Ve a la pestaña Applications ---> Deploy.
* Selecciona el archivo WAR generado en la carpeta target/ del proyecto. 