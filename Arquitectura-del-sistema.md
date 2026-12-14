## Arquitectura general

La aplicación sigue una arquitectura monolítica modular, en la que los distintos componentes y funcionalidades se encuentran integrados dentro de un mismo proyecto Django.

A nivel funcional, el sistema se organiza en dos aplicaciones internas, app_principal y app_gestion, cuya separación responde a los distintos tipos de usuarios que interactúan con el sistema: visitantes y administradores, respectivamente.

Cada aplicación agrupa las funcionalidades correspondientes a su tipo de usuario, manteniendo una separación de responsabilidades dentro del proyecto. Ambas comparten la estructura y configuración general de Django, formando parte de una única aplicación web.

Esta organización permite mantener diferenciadas las funcionalidades públicas y administrativas, facilitando el mantenimiento y la evolución del sistema. Además, busca establecer una base modular que facilite una posible separación entre backend y frontend en el futuro, permitiendo evolucionar hacia una arquitectura en la que ambos componentes puedan desarrollarse y mantenerse de manera independiente.

## Organización del proyecto

El proyecto se encuentra organizado en directorios que permiten separar las aplicaciones, los archivos de configuración y los recursos utilizados por la aplicación. La estructura general se puede dividir en las siguientes partes:

- Carpeta de aplicación: cada aplicación Django del proyecto cuenta con su propio directorio, que contiene los archivos y componentes correspondientes a su funcionamiento. Las aplicaciones son: app_principal, app_gestion.
- Carpeta del proyecto: contiene los archivos de configuración principales de Django, incluyendo la configuración general, las rutas y los demás componentes necesarios para la ejecución de la aplicación.
- Media: directorio destinado al almacenamiento de archivos multimedia cargados desde el sistema, como imágenes.
- Templates: contiene las plantillas generales utilizadas por el proyecto, incluyendo el archivo robots.txt.
- Archivos de configuración y gestión: incluye archivos como manage.py, requirements.txt, pytest.ini y .gitignore, utilizados para la administración del proyecto, la gestión de dependencias, la configuración de pruebas y el control de versiones.

## Aplicaciones Django

Como se mencionó anteriormente, el proyecto se encuentra dividido en dos aplicaciones Django, app_principal y app_gestion, cada una encargada de agrupar las funcionalidades correspondientes a un determinado tipo de usuario. Esta organización permite separar responsabilidades y mantener una estructura modular dentro del proyecto.

- app_principal: agrupa las páginas, vistas, modelos y plantillas relacionadas con el sitio web institucional, destinadas a los usuarios de tipo visitante.
- app_gestion: reúne las funcionalidades destinadas a los usuarios de tipo administrador, incluyendo el sistema de gestión de contenido personalizado y la administración de usuarios mediante una interfaz basada en el panel nativo de Django.

Cada aplicación cuenta con sus correspondientes pruebas automatizadas, destinadas a verificar el correcto funcionamiento de sus funcionalidades.
