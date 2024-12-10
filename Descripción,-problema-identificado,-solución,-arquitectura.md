# Información general del programa:

* ### Descripción
El proyecto es un Sistema de Gestión de Tickets y Dashboard diseñado para registrar, administrar, asignar y visualizar el estado de tickets de soporte técnico. Este sistema permite a los usuarios crear tickets de manera eficiente, asignarlos a ingenieros responsables y supervisar su progreso mediante métricas y actividades recientes mostradas en un dashboard.

![image](https://github.com/user-attachments/assets/2fb89fc9-d033-43d5-9a50-0f976d4aca7a)


* ### Problema identificado
El problema principal identificado fue la falta de un sistema centralizado para gestionar tickets de soporte en la organización donde trabajo, provocando desorganización y falta de visibilidad de los tickets internos. 
 
* ### Solución  

La solución propuesta es un sistema de gestión de tickets que:

Permite a los usuarios registrar tickets con datos como ID, descripción, prioridad, estado y categoría.
Asigna tickets automáticamente a un ingeniero disponible seleccionado por el usuario.
Proporciona un dashboard en tiempo real que muestra:
* Métricas principales: cantidad de tickets abiertos y en progreso.
* Actividad reciente: últimos tickets registrados o modificados.
* Utiliza un archivo CSV como almacenamiento para facilitar la implementación y reducir la complejidad de la infraestructura.

* ### Arquitectura

El proyecto utiliza una arquitectura MVC con:

* Frontend: HTML, CSS y JavaScript para la interfaz de usuario.
* Backend: Java Servlets para la lógica de negocio y GlassFish como servidor de aplicaciones.
* Persistencia: Archivos CSV para almacenar datos de tickets y actividades recientes.