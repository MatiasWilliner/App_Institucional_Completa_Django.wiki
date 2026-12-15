## Funcionalidades para visitantes

### Navegación e información institucional

El sitio cuenta con una barra de navegación que permite acceder a las distintas secciones y contenidos. Entre ellas se encuentran las páginas generales, como Inicio y Nuestra Historia, y otras secciones específicas, como Novedades, Trabajo y Contacto.

<p align="center">
  <img width="1000" height="150" alt="image" src="https://github.com/user-attachments/assets/348ec58e-251a-4c12-aced-481c389b3576" />
</p>

<p align="center">
  <img width="500" height="800" alt="home" src="https://github.com/user-attachments/assets/d9748b8e-964c-49f1-b6d2-92e3f119a83b" />
  <img width="500" height="800" alt="sobre_nosotros" src="https://github.com/user-attachments/assets/f287c06c-3492-465c-aea3-0cb8d80f6eb1" />
</p>

### Consulta novedades

La sección Novedades reúne las publicaciones relacionadas con noticias y eventos de la organización. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información de cada publicación. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Noticias

Se puede consultar el listado de noticias publicadas y acceder al detalle de cada una para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada noticia a través de distintas redes sociales.

<p align="center">
  <img width="600" height="700" alt="noticias" src="https://github.com/user-attachments/assets/139b9c5f-6c93-466c-8959-e38c4e6f74c3" />
  <img width="600" height="700" alt="detalle_noticia" src="https://github.com/user-attachments/assets/82f75b96-b397-4e37-bf57-814ba0d89056" />
</p>

#### Eventos

Se puede consultar el listado de eventos publicados y acceder a un calendario que permite visualizar las actividades programadas según sus fechas. Además, cada evento puede incluir un enlace de inscripción que permite acceder al formulario o plataforma correspondiente para registrarse.

<p align="center">
  <img width="600" height="800" alt="eventos" src="https://github.com/user-attachments/assets/7e7c8954-9442-4295-9556-a9bc31e39831" />
</p>

<p align="center">
  <img width="600" height="450" alt="calendario" src="https://github.com/user-attachments/assets/a82495cb-0ecd-4fb0-ac58-f9e3d3a9843a" />
</p>

### Consulta actividades de la organización

La sección Trabajo reúne los contenidos relacionados con las áreas de trabajo de la organización y los talleres que se desarrollan. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información resumida de cada elemento. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Áreas de trabajo

Se puede consultar el listado de áreas de trabajo de la organización y acceder a información sobre cada una de ellas para conocer sus objetivos y actividades.

<p align="center">
  <img width="600" height="450" alt="areas" src="https://github.com/user-attachments/assets/d9c6d308-b2e4-4d90-bc58-d9e63d1700e6" />
</p>

#### Talleres

Se puede consultar el listado de talleres y acceder al detalle de cada uno para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada taller a través de distintas redes sociales y acceder a un enlace de inscripción cuando se encuentra disponible.

<p align="center">
  <img width="600" height="700" alt="talleres" src="https://github.com/user-attachments/assets/0dc249c9-035a-4d7a-92c7-f29bad9d4f61" />
  <img width="600" height="700" alt="detalle_taller" src="https://github.com/user-attachments/assets/87963b87-a9e0-49ec-8a52-1e20a3d2fb09" />
</p>

### Contactar con la organización

Esta sección permite consultar los datos de contacto de la organización y acceder a un formulario para enviar consultas por correo electrónico. El formulario incorpora Google reCAPTCHA como mecanismo de protección frente a envíos automatizados y mensajes no deseados (spam).

## Funcionalidades para administración

### Gestión de contenidos mediante administrador de contenido personalizado

Para la gestión del contenido dinámico del sitio se desarrolló un panel de administración personalizado, diseñado con el objetivo de ofrecer una interfaz sencilla e intuitiva, que permita a usuarios sin conocimientos técnicos realizar las tareas de gestión de manera rápida y sin dificultades.

El panel cuenta con diferentes menús y submenús que organizan la navegación entre las distintas secciones del sistema. Para facilitar el acceso a las funcionalidades, los elementos se presentan mediante tarjetas (cards) que permiten identificar visualmente cada sección.

Además, incorpora una barra de navegación que facilita el desplazamiento entre las distintas áreas del administrador. En cuanto a su diseño visual, se buscó mantener una línea estética coherente con la interfaz de la parte destinada a los visitantes, conservando una identidad visual uniforme en toda la aplicación.

<p align="center">
  <img width="600" height="450" alt="iniciar_sesion" src="https://github.com/user-attachments/assets/84ac042a-5d18-4f5f-97c8-af176dc2e0a3" />
  <img width="600" height="450" alt="menu_gestion_general" src="https://github.com/user-attachments/assets/6fa7eb3a-de4a-4a93-ac16-4bce9a7b7c30" />
</p>

<p align="center">
  <img width="600" height="450" alt="menu_novedades" src="https://github.com/user-attachments/assets/a47da877-6aec-4ef6-8b50-2ce02d6b9b44" />
  <img width="600" height="450" alt="submenu_noticias" src="https://github.com/user-attachments/assets/f8af1617-13ed-43df-aedb-bd1dfe62c824" />
</p>

#### Páginas de gestión de contenido

Las páginas destinadas a las operaciones de gestión de contenido (ABM: alta, baja y modificación) utilizan DataTables para presentar los elementos registrados mediante tablas interactivas. Esta herramienta proporciona funcionalidades que facilitan la consulta y administración de la información, como ordenamiento de registros, navegación entre páginas y búsqueda de elementos.

Asimismo, se implementó un sistema de notificaciones que informa al usuario sobre el resultado de las distintas operaciones realizadas, permitiéndole conocer si una acción se completó correctamente o si se produjo algún inconveniente.

Para mejorar la experiencia de uso, se utiliza AJAX para realizar las operaciones de manera asíncrona. De esta forma, cuando se carga, modifica o elimina un elemento, únicamente se actualiza la tabla correspondiente, evitando la recarga completa de la página.

Cada página de gestión dispone de diferentes modales, accesibles mediante botones, que permiten realizar las operaciones correspondientes. Estos modales están diseñados para ser reutilizables entre los distintos tipos de elementos, adaptando dinámicamente sus campos y contenidos según la operación y el elemento que se esté gestionando.

<p align="center">
  <img width="600" height="450" alt="abm_noticias" src="https://github.com/user-attachments/assets/c80a119d-87dd-49d4-b2b4-16bb3397bd33" />
</p>

##### Modal de carga

Permite registrar nuevos elementos en el sistema. Contiene los campos necesarios para completar la información requerida, los cuales varían según el tipo de contenido que se desea incorporar.

<p align="center">
  <img width="208" height="461" alt="modal_cargar" src="https://github.com/user-attachments/assets/8c561890-260f-4408-8213-2a44c9cdb3f8" />
</p>

##### Modal de edición

Permite modificar la información de un elemento previamente registrado. Al abrirse, sus campos se completan automáticamente con los datos actuales del elemento seleccionado, facilitando su consulta y modificación.

<p align="center">
  <img width="209" height="491" alt="modal_editar" src="https://github.com/user-attachments/assets/3ae9dc2c-da3c-41e9-950b-cb95c2a580fd" />
</p>

##### Modal de eliminación

Permite eliminar un elemento previamente seleccionado. Presenta una instancia de confirmación para que el usuario pueda verificar la operación antes de llevarla a cabo.

<p align="center"> 
  <img width="604" height="173" alt="modal_eliminar" src="https://github.com/user-attachments/assets/3d5bd388-1d54-49da-bdf0-cfda031f6e12" />
</p>

### Administración de usuarios y elementos internos

Esta sección permite acceder a las herramientas destinadas a la administración de usuarios mediante una versión personalizada del panel de administración de Django.

<p align="center">
  <img width="600" height="300" alt="inicio_sesion_admin" src="https://github.com/user-attachments/assets/93b83bc4-16e2-418a-93de-5c0b5708d80a" />
</p>

#### Panel de administración y secciones generales

El panel de administración se configuró y adaptó para ofrecer únicamente las funcionalidades relacionadas con la gestión de usuarios. Esta simplificación busca evitar confusiones y facilitar su utilización por parte de usuarios sin conocimientos técnicos, que constituyen el público al que está destinada esta interfaz.

Para ello, se realizaron ajustes en la configuración y apariencia del panel, restringiendo las opciones visibles a aquellas necesarias para las tareas de administración de usuarios. De esta manera, se ofrece una interfaz más sencilla y directa, que facilita el acceso a las herramientas disponibles.

<p align="center">
  <img width="600" height="300" alt="menu_admin" src="https://github.com/user-attachments/assets/78da243a-cf1b-4776-bdba-14db3e043b94" />
</p>

#### Gestión de usuarios

La creación, modificación y eliminación de usuarios se realiza mediante las funcionalidades proporcionadas por Django Admin. A través de esta interfaz, los administradores pueden consultar los usuarios registrados y realizar las operaciones necesarias para mantener y gestionar las cuentas de acceso al sistema.

<p align="center">
  <img width="600" height="300" alt="formulario_alta_usuario" src="https://github.com/user-attachments/assets/4fda908e-c7d8-45ba-a968-69806452d8e6" />
  <img width="600" height="300" alt="formulario_modificar_usuario" src="https://github.com/user-attachments/assets/24f6fb7d-94d9-4669-8417-4634bf87af84" />
</p>