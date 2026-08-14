# Documentación técnica

## Tipos de usuarios

Se identificaron dos tipos de usuarios dentro de la aplicación: visitantes y administradores.

Los visitantes pueden acceder e interactuar con las funcionalidades disponibles en el sitio público, mientras que los administradores cuentan con permisos para gestionar el contenido de la aplicación.

Si bien todos los administradores disponen de los mismos permisos, existe un superusuario principal que no puede ser eliminado. Esta medida busca garantizar la existencia permanente de una cuenta con acceso administrativo para evitar que la aplicación quede sin un usuario con permisos de gestión.

## Casos de uso

A continuación, se presenta el diagrama de casos de uso, en el que se detallan los diferentes casos de uso identificados para la aplicación.

<p align="center">
 <img width="841" height="527" alt="Diagrama de casos de uso" src="https://github.com/user-attachments/assets/64e648d2-115b-4ab7-8c3b-c6735629233b" />
</p>

## Modelo de datos

A continuación, se muestra el modelo de datos de la aplicación, en el que se presentan tanto las tablas propias de Django como las tablas correspondientes a las aplicaciones desarrolladas para el proyecto.

- Tablas propias del proyecto

<p align="center">
 <img width="698" height="517" alt="modelo de datos especifico" src="https://github.com/user-attachments/assets/17dd3151-90bc-48ee-956a-69a9d55a4ef9" />
</p>

- Tablas de Dajngo

<p align="center">
 <img width="854" height="750" alt="modelo de datos generico" src="https://github.com/user-attachments/assets/e65af0a7-55ee-4882-be7a-db4378131cf1" />
</p>