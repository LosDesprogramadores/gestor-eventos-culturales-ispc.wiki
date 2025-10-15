## NOVEDADES EVIDENCIA 6. Quinto SPRINT.

●	Moreno Juan Ignacio:

En cuanto a la infraestructura, creé una Base de datos PostgreSQL. Re-hice el Script de la base de datos, corregí la nomenclatura del Modelo Relacional y también me encargué de hacer el DER.
En la parte de desarrollo, preparé el entorno de desarrollo para el backend con Django, luego implementé los módulos de GEC. Realicé una mejora crucial al crear un enum para el estado de evento.
Documenté la planning y contribuí en la planificación del sprint. Finalmente, me encargué de hacer notificaciones por medio de emails cuando un usuario se registra a un evento.


●	Tomás Monton:

Para este sprint para el backend, trabajé en el armado inicial y en la lógica de datos, preparé el entorno de desarrollo con Django, implementé los módulos de GEC y me encargué de crear los endpoints para Datos. Además, realicé una mejora crucial al convertir Rol en un enum y corregí el formulario de Registro.
En cuanto a la organización del proyecto, corregí las estructuras de carpetas y creé la rama release, lo que nos da mayor orden.
Finalmente, dediqué tiempo a la documentación y ceremonias: documenté la daily y la retrospectiva, actualicé el README y las novedades en la wiki. También participé en la planificación. Por último, preparé los entregables para el cierre del sprint.


●	Alan Marini:

Este Sprint 5 me concentré principalmente en sentar las bases de la aplicación.
Aseguré el arranque del proyecto preparando todo el entorno de desarrollo con Django y luego implementé los módulos de GEC, que son esenciales para la gestión de componentes y eventos.
Se implemento el password hasheado, garantizando que las credenciales de los usuarios estén protegidas.
También me encargué de la experiencia del usuario al crear los filtros para los eventos, lo que facilitará mucho la navegación y búsqueda dentro de la plataforma.
Finalmente, trabajé en la creación del versionado con TAG.


●	Julio Martin:

Me centré en varias mejoras clave del frontend: por un lado, logré refactorizar el CSS, Por otro lado, solucioné un detalle visual importante al corregir el problema del Footer.
En cuanto a la lógica de la aplicación, trabajé en la funcionalidad de registro: actualicé el servicio de inscripción y creé los endpoints necesarios para la inscripción.
Además de estas tareas de desarrollo y mejoras, participé en la planificación para definir los objetivos del sprint y el desarrollo de las issues para cada integrante. Mi rol en el frontend me permitió darle un flujo de trabajo al proyecto para dirigirlo a lo importante para este sprint y no perder tiempo en cosas extras.


●	Portillo Marcelo Martin: 

Comencé asegurando el backend creé una Base de datos PostgreSQL en Render y luego el proyecto para GEC también en Render. Esto nos permitió arrancar el desarrollo del backend: preparé el entorno de desarrollo con Django e implementé los módulos de GEC.

Mi foco principal estuvo en la lógica de datos y la comunicación para que el backend estuviera listo para que mis compañeros avances con el desarrollo del mismo, creé los endpoints para usuario y también los endpoints para evento. Además, realicé una mejora fundamental al crear la categoría de evento como ENUM.

En cuanto a la estructura y organización, corregí la nomenclatura del Modelo Relacional, corregí las estructuras de carpetas del proyecto. Por último, participé en la planificación del sprint.


## NOVEDADES EVIDENCIA 5. Cuarto SPRINT.

●	Moreno Juan Ignacio:

En este sprint trabajé en el DER, la base de datos (DB), el modelo relacional y también en el dinamismo utilizando la db.json. Al principio fue un poco complicado avanzar con algunos puntos, pero gracias al apoyo y acompañamiento del grupo pude ir resolviendo las dificultades y finalmente completar cada una de las tareas planteadas

●	Tomás Monton:

En este sprint del lado del frontend me encargué del dinamismo de la vista de registro nuevo usuario, integrando un servicio para el mismo haciendo el flujo, conectando el componente al servicio y en el servicio haciendo la lógica de envio de los datos a la hora de querer registrar un nuevo usuario, de ahí hace la conexión a la base de datos simulada en un json. Está en desarrollo para el próximo sprint darle una mejor lógica. También me encargué de la documentación necesaria, actualizar la wiki, el readme, las novedades del equipo y los entregables correspondientes de cada materia/modulo. 

●	Alan Marini:

*Inicio de sesión y Deslogueo: Implementé el servicio de autenticación con Inicio de sesión y Deslogueot, guardando la sesión en localStorage. Definí y mapeé los roles (ANON, USER y GESTOR). Integré el formulario de inicio de sesión con Reactive Forms usando las notaciones modernas de Angular (@if).También sumé la opción de “Recordarme”, que guarda y precarga el mail.*Navbar dinámico Hice que el navbar cambie según el rol del usuario: ANON (visitante) → Inicio, Registro/Inicio Sesion, Quiénes Somos, Contacto. USER → Inicio, Panel Usuario, Quiénes Somos, Contacto + Cerrar Sesión. GESTOR → igual que USER pero con el Panel de Gestor adicional. Agregué el botón de Cerrar Sesión, funcional.*Unifique estilos globales aunque sigo trabajando en mejorar el CSS

●	Julio Martin:

Me encargué en este sprint de darle la parte dinámica a la creación del panel de gestor, dónde en el mismo, ingresa las credenciales cumpliendo el rol. Este puede añadir nuevos eventos, llenando los datos que al formulario para agregar el evento. también se puede eliminar el evento agregado saliendo una notificación como ventana preguntándote sobre la confirmación del evento. Se agregó un botón de editar, donde la idea es darle la funcionalidad de remplazar información de un evento ya creado.
Por otro lado me encargué de realizar la planning, gestionar las ceremonias, y el acompañamiento del equipo de desarrollo en sus tareas, me encargué del Kanban, la creación de tareas y la asignación de la misma.

●	Portillo Marcelo Martin: 

Back * Participación en la creación del Diagrama Entidad–Relación (DER), modelo relacional y generación del script de base de datos.
Front *En la sección quienes-somos.* Se agrego un servicio que consuma la lista de miembros hospedado en db.json a traves de json-server para que la pagina de la sección sea dinámica.* Se creo una clase ClassMiembro de quienes somos para tener una estructura definida de los atributos a utilizar y el acceso a ellos a traves de los getter para una mejor organización del código.* Se reubicó y optimizó el CSS, corrigiendo estilos y mejorando la mantenibilidad.En la sección Contacto:* Se reemplazaron los estilos del formulario para que tengan la estéticas de los demás forms.* Se agregó lógica de validación para mejorar la experiencia del usuario y asegurar la consistencia de los datos ingresados.

## NOVEDADES EVIDENCIA 4. Tercer SPRINT.


●	Moreno Juan Ignacio:

En este sprint avancé con la creación del componente PanelUsuario , donde armé la vista con su HTML y CSS, integrando fuentes personalizadas . También configuré las rutas en app.routes.ts para que el panel se acceda correctamente como panel-usuario, junto con el resto de las secciones de la app. Además, trabajé en los estilos del componente Contacto, mejorando la presentación del formulario y unificando la tipografía y diseño con todo el proyecto.

●	Tomás Monton:

En el desarrollo del sprint 3 mi rol fue crear uno de los componentes compartidos como el footer, agregarle su HTML y su estilo, de esta manera se utilizó el selector del componente en todas las vistas y la página principal. Seguido se me había asignado crear el componente de la página registro nuevo usuario, la estructura HTML y su CSS, sistema de ruteo y las validaciones del formulario. Le asigné etiquetas a las issues de las historias de usuario y mantuve el funcionamiento del kanban pasando los estados de las tareas que se me asignaron. Ayudé con la organización de los entregables, la actualización de los archivos, las novedades y la wiki. Me tocó documentar la retrospective.

●	Alan Marini:

En este sprint estuve trabajando en el login del gestor de eventos culturales. Armé el formulario y cree el componente de Inicio Sesión, para que los usuarios puedan iniciar sesión con email y contraseña, y agregué validación en tiempo real usando Angular y Reactive Forms, así los campos muestran mensajes de error si están vacíos o no cumplen las reglas (como email inválido o contraseña menor a 8 caracteres).

●	Julio Martin:

En el sprint como scrum master me encargue de organizar las ceremonias, empezando por el desarrollo de la plannig para avanzar con el sprint 3 luego dándole lugar a la daily y la retrospective al final del sprint. Me encargué de inicializar el proyecto en angular, la estructuración de carpetas y la organización del ruteo. Me tocó crear el componente home y el componente detalle de evento. Organizamos y realizamos de manera colaborativa los diagramas de clases, modularización y el de flujo de relación modulo-clase, se realizó la modularización del sistema determinando las clases necesarias para el módulo con sus atributos y métodos.

●	Portillo Marcelo Martin: 

En este sprint avancé con la creación del componente Quiénes Somos en Angular 20, desarrollando la vista con su HTML y CSS utilizando Bootstrap para mostrar de forma clara la identidad del proyecto. Además, participé en la estructuración y organización de los componentes de la aplicación, manteniendo un orden coherente en el proyecto. También agregue configuración del ruteo del componente, integrando correctamente para que la navegación sea accesible y consistente con el resto del sistema.

●	Huk Romina Vanesa:

La integrante Romina Huk (Desarrolladora) no continúa en el proyecto.



## NOVEDADES EVIDENCIA 3. Segundo SPRINT.


* Moreno Juan Ignacio:

En esta segunda parte del desarrollo,  fue más fluido y liviano. A diferencia de la etapa anterior, ya tenía una base más sólida en lo que se venia y eso me ayudó a encarar las tareas con mayor seguridad.lo que me hizo llegarbien con los tiempos, lo cual me permitió organizarme mejor y trabajar con menos presión.

Aproveché esta etapa para investigar más sobre Bootstrap, ya que quería aplicarlo de la mejor forma. Gran parte de los elementos que agregué los aprendí investigando por mi cuenta, leyendo documentación oficial y probando ejemplos que encontraba en internet o video.

Aplicar Bootstrap me hizo entender otras formas de trabajar mas rapida y sencilla , especialmente con las grillas y los componentes como botones, tarjetas y contenedores. Eso me ayudó a mantener una estética uniforme con el resto del sitio y a centrarme más en detalles de diseño sin tener que escribir tanto código desde cero.

* Tomás Monton: 

Para el sprint 2 me encargué de cumplir con el goal del proyecto enfocandome en las tareas que se me asignaron, cumpliendo así con el desarrollo de la web responsive aplicando bootstrap en las tareas de agregar responsive al footer, al registro de nuevo usuario y al detalle de evento. Por otro lado desempeñe la tarea de crear el portafolio personal aplicando bootstrap y un estilo personal a la web. Aprendí del desarrollo de este framework. Ayude con la organización y actualización de los entregables, y de las nodedades del equipo con lo que cada uno hizo. 

Tuve un problema al tocar la main que tuve que revertir, fue por un error de distracción :), me encargué de revisar que las paginas cumplan con el goal y de ver si modificaba algunas imagenes y reorganizaba algun que otro código. 

* Huk Romina Vanesa:

En esta etapa del proyecto se realizó la integración de Bootstrap en las páginas que veníamos desarrollando. En mi caso particular, trabajé sobre el formulario de contacto, asegurando que mantuviera la coherencia estética con el resto de las pantallas del sitio. Además, se corrigieron diversos errores señalados por el docente, con el objetivo de mejorar la calidad y presentación general del proyecto.

Otra tarea importante fue la creación del portfolio personal de cada integrante del grupo. Este fue un desafío, ya que implicó encontrar la forma adecuada de plasmar nuestros objetivos y presentar nuestras habilidades de forma clara y atractiva.

Cabe mencionar que, en algunos momentos, tuve ciertas dificultades al combinar CSS personalizado con las clases de Bootstrap, pero con práctica y revisión pude superarlas y cumplir con los requerimientos propuestos.

* Alan Marini: 

Durante este sprint, estuve trabajando en el navbar, donde implementé Bootstrap para las barras de navegación. Tuve varios inconvenientes al realizar la transición de CSS puro a Bootstrap hasta lograr que todo quedara correctamente alineado. Una vez resuelto, me dediqué a realizar los cambios en todas las páginas y asegurarme de que todo fuera responsivo y sin conflictos.

Afortunadamente, como trabajamos de manera organizada, cada uno se encarga de una sección o página específica, lo que evitó conflictos al subir nuestros cambios. La buena comunicación a través de WhatsApp y Discord también fue clave para mantener todo en orden.

* Julio Martin:

Me encargue de la organización del desarrollo del sprint 2 asignandoles las tareas correspondientes a los integrantes del equipo, llevé a cabo las ceremonias en el sprint para que podamos hacerlas correctamente, Documente dichas ceremonias y fueron agregadas en una página de la wiki, por otro lado aplique bootstrap al body del index para que pueda quedar responsive y se adapte a cualquier dispositivo. Desarrolle el diagrama de clases utilizando la herramienta de draw.io.

* Portillo Marcelo Martin:

Me encargué de desarrollar la página de quienes somos agregando un diseño responsive utilizando la herramienta de bootstrap eso para el fronted, ayude en la creación del diagrama de clases, definiendo relaciones, atributos, métodos y nombres de las clases. 



## NOVEDADES EVIDENCIA 2. PRIMER SPRINT.


* Huk Romina Vanesa:

Durante el Sprint 1 de este proyecto se realizó un trabajo colaborativo con una adecuada división de tareas. Se trabajó de manera constante y se destacó la comunicación fluida del equipo, así como la realización de reuniones diarias que permitieron cumplir con los objetivos propuestos.

En lo personal, trabajé en el desarrollo del formulario de contacto utilizando HTML estático y CSS. Esta tarea no presentó mayores dificultades debido a mis conocimientos previos en estas tecnologías. Además, participé en la identificación de las tablas, sus atributos y relaciones para el diseño de la base de datos. Esta actividad se complementó con una puesta en común, donde expusimos de forma oral las diferentes posibilidades y definimos una estructura consensuada.

También se realizó una revisión general del código para ajustarlo a las buenas prácticas y normas de HTML5.

Una de las dificultades que enfrenté fue la implementación del flujo de trabajo con Git (GitFlow). Sin embargo, gracias al acompañamiento y explicaciones del equipo, logré comprender el proceso y continuar con el desarrollo de forma adecuada.

* Moreno Juan Ignacio:

Para este trabajo, lo primero que hice fue traer el repositorio desde GitHub. Me costó un poco al principio porque no tenía muy claro el tema ya que hace mucho no lo hacia, pero un compañero me ayudó con los comandos y también a crear mi propia rama para poder trabajar sin problemas.

Después de eso, trabajé en el desarrollo del panel de usuario y panel de datos. Armé toda la estructura HTML, pensando en que se vea como lo diseñamos simulando a lo que va a ser. Me enfoqué en que sea todo visual, sin lógica funcional, así que usé solo HTML y CSS. Al principio se me complicó un poco separar bien el diseño en el archivo style.css, pero con práctica y prueba y error, logré dejarlo ordenado y que se vea bien.

La parte del diseño la hice tratando de mantener el mismo estilo que tenía el resto del proyecto. Agregué botones, contenedores, títulos, y me aseguré de que todo esté centrado y con un estilo prolijo.

La parte de la creación de las tablas con los atributos, que hicimos junto al grupo que se encargaba del backend. Eso lo hicimos en conjunto para que todo coincida bien después.

En general, estoy conforme con el resultado porque fui resolviendo los problemas por mi cuenta y aprendí bastante en el proceso con el apoyo del equipo.


* Tomás Monton: 

Durante el sprint 1 y de manera colaborativa, dividimos las tareas, quedándome asignada la responsabilidad de en la issue #13 desarrollar el formulario de registro de nuevo usuario, aplicando los estilos basándose en los del sistema.
También con la issue #25 diseñando e integrando el pie de página (Footer), con enlaces de dos páginas y redes sociales.
Por medio de la issue #51 se estableció un detalle de evento de manera basica por el momento y fija, con el objetivo de poder agregarle funcionalidades nuevas a futuro.
Por último, implementamos el mismo color de las tarjetas del index en las tarjetas de detalle del evento.
Para agregar tuve en cuenta en mis commits la estandarización propuesta por el scrum master (Conventional Commits), fusionando los cambios de mi rama a la de desarrollo y subiéndolos al remoto, documentando de manera clara en los Pull Requests.


* Portillo Marcelo Martin:

En el sprint 1, las tareas se dividieron de forma equitativa y, gracias a una comunicación fluida en el equipo, pudimos avanzar sin mayores dificultades.

A mí me asignaron las tareas de crear las páginas “Quiénes somos” (#73), usando HTML5 y CSS3, y revisar el footer (#71), asegurándome de que cumpliera con los estándares W3C.

Además, participé en las tareas del equipo backend, donde definimos las tablas (#40), las relaciones entre ellas (#43), los atributos (#46) y el modelo de la base de datos (#20). Estas definiciones se hicieron en base a reuniones con mis compañeros, tomando en cuenta la normalización para construir el DER.

Por último, subimos todo al repositorio siguiendo la estandarización acordada con la tarea de “conventional commit”


* Alan Marini: 

Durante el desarrollo del proyecto participé activamente en la construcción de la interfaz del sistema. Me encargué de maquetar el encabezado (header) y su menú de navegación usando HTML y CSS, asegurándome de que se integrara bien y funcionara correctamente en todas las pestañas, aplicando los estilos predefinidos en tipografía y colores para mantener la coherencia visual.`

También desarrollé el panel de inicio de sesión (login) haciendo algunos ajustes de diseño para que todo quedara más pulido. Subí los avances y actualizaciones a la rama principal (main) del repositorio.`

Además, mantuve comunicación constante con el equipo, colaborando en la coordinación del trabajo y apoyando cuando surgieron problemas técnicos con la subida de cambios de algunos integrantes.


* Julio Martin:

En este primer sprint del proyecto del Gestor de Eventos culturales, trabajé en la estructura de maquetado, principalmente en las carpetas, el main y el body, sentando las bases para el desarrollo de la página.

Además, coordiné al equipo como scrum master, organizando las reuniones para planear las tareas, discutir las issues y estimar tiempos, lo que ayudó a mantener el trabajo ordenado desde el inicio.

Me encargué también de crear las issues, las historias de usuario y el tablero kanban para facilitar el seguimiento y la organización del equipo.

Por otro lado, me enfoqué en el contenido de la página de inicio, donde se mostrarán los eventos culturales, asegurando que la información principal estuviera bien presentada desde este primer avance.




## Participación en la etapa inicial del proyecto
* Moreno Juan Ignacio:
   Participé en la organización del trabajo, elaboración de historias de usuario, y definí parte de los requisitos funcionales para el sistema. También colaboré en el trabajo con el Documento IEEE 830 y la Plantilla de Historias de Usuario.

* Martín Julio César:
   Coordiné las reuniones y ayudé a guiar el proceso de definición de requisitos, estructuración del trabajo y la implementación de la Plantilla de Historias de Usuario en el Product Backlog.

* Marini Alan Darel:
   Contribuí a la creación de historias de usuario y la definición de los requisitos funcionales. Además, participé en la organización y revisión del Documento IEEE 830 para asegurar la correcta estructura del proyecto.

* Tomás Monton:
    Colaboré en las historias de usuario, y también me encargué de la creación de la wiki del proyecto para centralizar la información y facilitar la colaboración del equipo. A su vez, participé activamente en la elaboración del Documento IEEE 830.

* Portillo Marcelo Martin:
    Ayudé a definir las historias de usuario para gestores y administradores, enfocándome en la gestión de eventos. Trabajé en conjunto con el equipo para estructurar la Plantilla de Historias de Usuario.

* Huk Romina Vanesa:
    Contribuí en la creación de historias de usuario y en la identificación de requisitos funcionales relacionados con la exploración de eventos. Colaboré en la redacción del Documento IEEE 830.

Resumen común:
En esta fase inicial, todos colaboramos en la creación de historias de usuario y la definición de requisitos funcionales del sistema, utilizando la Plantilla de Historias de Usuario y el Documento IEEE 830 para organizar y estructurar el trabajo. Además, Tomás creó la wiki del proyecto para centralizar toda la información relevante.
