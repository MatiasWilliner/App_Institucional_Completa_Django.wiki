## Funcionalidades para visitantes

### Navegación e información institucional

El sitio cuenta con una barra de navegación que permite acceder a las distintas secciones y contenidos. Entre ellas se encuentran las páginas generales, como Inicio y Nuestra Historia, y otras secciones específicas, como Novedades, Trabajo y Contacto.

### Consulta novedades

La sección Novedades reúne las publicaciones relacionadas con noticias y eventos de la organización. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información de cada publicación. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Noticias

Se puede consultar el listado de noticias publicadas y acceder al detalle de cada una para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada noticia a través de distintas redes sociales.

#### Eventos

Se puede consultar el listado de eventos publicados y acceder a un calendario que permite visualizar las actividades programadas según sus fechas. Además, cada evento puede incluir un enlace de inscripción que permite acceder al formulario o plataforma correspondiente para registrarse.

### Consulta actividades de la organización

La sección Trabajo reúne los contenidos relacionados con las áreas de trabajo de la organización y los talleres que se desarrollan. Ambas secciones cuentan con listados de contenidos presentados mediante tarjetas (cards), que permiten visualizar información resumida de cada elemento. Además, disponen de filtros para facilitar la búsqueda de contenidos y paginación para organizar la visualización de los resultados.

#### Áreas de trabajo

Se puede consultar el listado de áreas de trabajo de la organización y acceder a información sobre cada una de ellas para conocer sus objetivos y actividades.

#### Talleres

Se puede consultar el listado de talleres y acceder al detalle de cada uno para visualizar su información completa. Además, desde la página de detalle es posible compartir el enlace de cada taller a través de distintas redes sociales y acceder a un enlace de inscripción cuando se encuentra disponible.

### Contactar con la organización

Esta sección permite consultar los datos de contacto de la organización y acceder a un formulario para enviar consultas por correo electrónico. El formulario incorpora Google reCAPTCHA como mecanismo de protección frente a envíos automatizados y mensajes no deseados (spam).

## Funcionalidades para administración

### Gestión de contenidos mediante administrador de contenido personalizado

Para la gestión del contenido dinámico del sitio se desarrolló un panel de administración personalizado, diseñado con el objetivo de ofrecer una interfaz sencilla e intuitiva, que permita a usuarios sin conocimientos técnicos realizar las tareas de gestión de manera rápida y sin dificultades.

El panel cuenta con diferentes menús y submenús que organizan la navegación entre las distintas secciones del sistema. Para facilitar el acceso a las funcionalidades, los elementos se presentan mediante tarjetas (cards) que permiten identificar visualmente cada sección.

Además, incorpora una barra de navegación que facilita el desplazamiento entre las distintas áreas del administrador. En cuanto a su diseño visual, se buscó mantener una línea estética coherente con la interfaz de la parte destinada a los visitantes, conservando una identidad visual uniforme en toda la aplicación.

#### Páginas de gestión de contenido

Las páginas destinadas a las operaciones de gestión de contenido (ABM: alta, baja y modificación) utilizan DataTables para presentar los elementos registrados mediante tablas interactivas. Esta herramienta proporciona funcionalidades que facilitan la consulta y administración de la información, como ordenamiento de registros, navegación entre páginas y búsqueda de elementos.

Asimismo, se implementó un sistema de notificaciones que informa al usuario sobre el resultado de las distintas operaciones realizadas, permitiéndole conocer si una acción se completó correctamente o si se produjo algún inconveniente.

Para mejorar la experiencia de uso, se utiliza AJAX para realizar las operaciones de manera asíncrona. De esta forma, cuando se carga, modifica o elimina un elemento, únicamente se actualiza la tabla correspondiente, evitando la recarga completa de la página.

Cada página de gestión dispone de diferentes modales, accesibles mediante botones, que permiten realizar las operaciones correspondientes. Estos modales están diseñados para ser reutilizables entre los distintos tipos de elementos, adaptando dinámicamente sus campos y contenidos según la operación y el elemento que se esté gestionando.

##### Modal de carga

Permite registrar nuevos elementos en el sistema. Contiene los campos necesarios para completar la información requerida, los cuales varían según el tipo de contenido que se desea incorporar.

##### Modal de edición

Permite modificar la información de un elemento previamente registrado. Al abrirse, sus campos se completan automáticamente con los datos actuales del elemento seleccionado, facilitando su consulta y modificación.

##### Modal de eliminación

Permite eliminar un elemento previamente seleccionado. Presenta una instancia de confirmación para que el usuario pueda verificar la operación antes de llevarla a cabo.

### Administración de usuarios y elementos internos

Esta sección permite acceder a las herramientas destinadas a la administración de usuarios mediante una versión personalizada del panel de administración de Django.

#### Panel de administración y secciones generales

El panel de administración se configuró y adaptó para ofrecer únicamente las funcionalidades relacionadas con la gestión de usuarios. Esta simplificación busca evitar confusiones y facilitar su utilización por parte de usuarios sin conocimientos técnicos, que constituyen el público al que está destinada esta interfaz.

Para ello, se realizaron ajustes en la configuración y apariencia del panel, restringiendo las opciones visibles a aquellas necesarias para las tareas de administración de usuarios. De esta manera, se ofrece una interfaz más sencilla y directa, que facilita el acceso a las herramientas disponibles.

#### Gestión de usuarios

La creación, modificación y eliminación de usuarios se realiza mediante las funcionalidades proporcionadas por Django Admin. A través de esta interfaz, los administradores pueden consultar los usuarios registrados y realizar las operaciones necesarias para mantener y gestionar las cuentas de acceso al sistema.
