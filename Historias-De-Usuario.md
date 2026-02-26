# HU001  Registro de Turistas

| HU001 | Registro de Turistas| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario |	Como turista quiero poder registrarme en la página web y la app móvil para acceder a información personalizada. |
| Criterios de Aceptación | -  Registro con validación de datos obligatorios<br>- Confirmación por correo electrónico<br>- Asignación de rol turista<br>- Mensajes de error claros |
| Prototipo | Pantalla de inicio de sesión con campos de usuario y contraseña. |
| Notas Técnicas | Validación de campos, integración con Laravel, recuperación con token por correo, interfaz responsive. |
|criterio| Revisión | |
| Independiente |No depende de otros módulos, puede implementarse de forma autónoma. |
| Negociable | Los campos del formulario pueden ajustarse según necesidades. |
| Valiosa | Permite acceso personalizado a la plataforma. |
| Estimable | El esfuerzo de desarrollo puede calcularse en horas/sprints. |
| Pequeña | Puede implementarse en un sprint. |
| Comprobable | Validable mediante pruebas de registro exitoso y validaciones de error. |

---

# HU002  Visualización de Sitios Turísticos

| HU002 | Visualización de Sitios Turísticos| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder ver un listado de los sitios ecoturísticos disponibles en Risaralda con sus fotos y descripciones para elegir los que más me interesan. |
| Criterios de Aceptación | - Listado visible con imagen, nombre y descripción<br>- Información cargada desde base de datos<br>- Diseño adaptable a dispositivos móviles |
| Prototipo | Vista tipo tarjetas con imagen, nombre, descripción corta y botón “Ver más”. |
| Notas Técnicas | Consulta a base de datos mediante Laravel, paginación de resultados, API REST. |
|criterio| Revisión | |
| Independiente |Puede funcionar sin necesidad de registro obligatorio.	 |
| Negociable | El diseño visual puede modificarse. |
| Valiosa |Permite explorar y seleccionar destinos turísticos. |
| Estimable | El esfuerzo puede calcularse en horas/sprints. |
| Pequeña | Puede desarrollarse en un sprint. |
| Comprobable | Validable verificando que los datos se muestren correctamente. |

---

# HU003 Filtro por Categoría

| HU003 | Filtro por Categoría| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder filtrar los sitios ecoturísticos por categorías (ríos, montañas, senderismo, reservas naturales) para encontrar más rápido lo que busco. |
| Criterios de Aceptación | - Filtro funcional por categorías<br>- Actualización dinámica del listado<br>- Posibilidad de combinar filtros |
| Prototipo | Menú desplegable o botones de categorías visibles sobre el listado. |
| Notas Técnicas | Implementación de filtros en consultas backend con Laravel y parámetros dinámicos. |
|criterio| Revisión | |
| Independiente |No depende de otros módulos.	 |
| Negociable | Se pueden agregar o modificar categorías. |
| Valiosa |Mejora la experiencia de navegación del usuario. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | Puede implementarse en un sprint.	 |
| Comprobable | Validable aplicando filtros y verificando resultados correctos. |

---

# HU004 Opciones de Inicio de Sesión

| HU004 | Opciones de Inicio de Sesión| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder escoger si deseo iniciar sesión como invitado o registrarme. |
| Criterios de Aceptación | -  Opción de acceso como invitado<br>- Opción visible de registro<br>- Restricción de funciones para invitados |
| Prototipo | Pantalla inicial con botones “Ingresar como invitado” y “Registrarse”. |
| Notas Técnicas | Control de roles y permisos mediante middleware en Laravel.	|
|criterio| Revisión | |
| Independiente |Puede implementarse sin depender de otros módulos. |
| Negociable | El flujo puede modificarse según necesidades. |
| Valiosa |Facilita el acceso rápido al sistema. |
| Estimable | Puede calcularse en horas/sprints. |
| Pequeña | Implementable en un sprint. |
| Comprobable | Validable probando ambos tipos de acceso. |

---

# HU005 Contactar Administradores

| HU005 | Contactar Administradores| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder contactar a los administradores de la página o dejar un mensaje tanto en la página como por redes sociales. |
| Criterios de Aceptación | -  Formulario de contacto funcional<br>- Validación de campos obligatorios<br>- Envío exitoso del mensaje <br>- Enlaces visibles a redes sociales |
| Prototipo | Formulario con campos de nombre, correo y mensaje, junto a íconos de redes sociales. |
| Notas Técnicas | Integración con servicio de correo SMTP, validaciones backend en Laravel. |
|criterio| Revisión | |
| Independiente |No depende de otros módulos.	 |
| Negociable | El medio de contacto puede ajustarse. |
| Valiosa |Mejora la comunicación entre usuarios y administradores. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | Puede implementarse en un sprint. |
| Comprobable | Validable mediante prueba de envío de mensaje. |

---

# HU006 Detalle del Sitio Turístico

| HU006 | Detalle del Sitio Turístico| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder ver la información detallada de un sitio ecoturístico (tarifas) para planificar mejor mi experiencia. |
| Criterios de Aceptación | -  Visualización de información completa<br>- Ubicación visible<br>- Galería de imágenes disponible |
| Prototipo | Página individual del sitio con descripción ampliada y galería. |
| Notas Técnicas | Consulta por ID desde base de datos con Laravel. |
|criterio| Revisión | |
| Independiente |Depende del módulo de visualización de sitios. |
| Negociable | Se pueden agregar más datos informativos. |
| Valiosa |Permite planificar mejor la visita. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | Puede desarrollarse en un sprint. |
| Comprobable | Validable verificando que los datos se carguen correctamente. |

---

# HU007 Calificación y Comentarios

| HU007 | Calificación y Comentarios| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como turista quiero poder calificar y dejar comentarios sobre los sitios ecoturísticos que visité para ayudar a otros usuarios a tomar decisiones. |
| Criterios de Aceptación | -  Sistema de calificación por estrellas<br>- Campo para comentarios<br>- Solo usuarios registrados pueden comentar |
| Prototipo | Sección de comentarios debajo del detalle del sitio. |
| Notas Técnicas | Relación usuario-sitio en base de datos, validación de sesión activa. |
|criterio| Revisión | |
| Independiente |Depende del registro de usuarios. |
| Negociable | Puede limitarse número de comentarios. |
| Valiosa |Fomenta la interacción y confianza. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | Implementable en un sprint. |
| Comprobable | Validable publicando y visualizando comentarios. |

---

# HU008 Ver Otros Servicios

| HU008 | Ver Otros Servicios| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como turista quiero conocer opciones de hospedaje y restaurantes cercanos a mi ubicación deseada, incluyendo sus tarifas correspondientes. |
| Criterios de Aceptación | -   Listado de hospedajes y restaurantes<br>- - Visualización de tarifas
<br>- Ubicación visible |
| Prototipo | Sección adicional con tarjetas de servicios cercanos. |
| Notas Técnicas | Base de datos relacional y posible integración con mapas. |
|criterio| Revisión | |
| Independiente |Puede desarrollarse como módulo adicional. |
| Negociable | Puede integrarse con servicios externos. |
| Valiosa |Amplía la información turística disponible. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | Puede dividirse en subtareas. |
| Comprobable | Validable mostrando servicios correctamente. |

---

# HU009 Registro de Usuarios

| HU009 | Registro de Usuarios| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero registrarme para poder ver una mayor cantidad de lugares disponibles en la plataforma. |
| Criterios de Aceptación | -   Acceso restringido a contenido adicional<br>- Validación de registro obligatorio |
| Prototipo | Mensaje indicando necesidad de registro para acceder a más contenido. |
| Notas Técnicas | Control de permisos por rol en Laravel. |
|criterio| Revisión | |
| Independiente |Depende del módulo de autenticación. |
| Negociable | Puede ampliarse a membresías. |
| Valiosa |Incentiva el registro en la plataforma. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | 	Implementable en un sprint. |
| Comprobable | Validable restringiendo contenido a invitados. |

---

# HU010 Guardar como Favoritos

| HU010 | Guardar como Favoritos| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder guardar algunos de los sitios turísticos como favoritos y así encontrarlos más fácilmente. |
| Criterios de Aceptación | -   Botón de guardar visible<br>- Lista de favoritos accesible <br>- Persistencia en base de datos|
| Prototipo | Ícono de corazón o botón “Guardar”. |
| Notas Técnicas | Tabla intermedia usuario-sitio en base de datos. |
|criterio| Revisión | |
| Independiente |Depende de autenticación.	 |
| Negociable | Puede agregarse opción de eliminar favoritos. |
| Valiosa |Mejora experiencia personalizada. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | 	Implementable en un sprint. |
| Comprobable | Validable guardando y consultando favoritos. |

---

# HU011 Compartir Sitios en Redes Sociales

| HU011 |	Compartir Sitios en Redes Sociales | Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder compartir información de los sitios ecoturísticos directamente en mis redes sociales para invitar a otros a conocerlos. |
| Criterios de Aceptación | - Botón de compartir visible<br>- Redirección correcta a red social seleccionada<br> |
| Prototipo | Botones de redes sociales en el detalle del sitio. |
| Notas Técnicas |Integración con API de compartición de redes sociales. |
|criterio| Revisión | |
| Independiente |Puede desarrollarse como módulo adicional. |
| Negociable | Puede ampliarse a más redes sociales. |
| Valiosa | Aumenta la visibilidad de la plataforma. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | Implementable en un sprint.	 |
| Comprobable | Validable probando compartición exitosa.  |

---
# HU012 Notificaciones Personalizadas

| HU012 | Notificaciones Personalizadas | Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | 	Como usuario registrado quiero recibir notificaciones sobre nuevos sitios, eventos o promociones para estar siempre informado. |
| Criterios de Aceptación | - Notificaciones visibles en la cuenta del usuario<br>- Envío opcional por correo<br> |
| Prototipo | Ícono de campana con listado de notificaciones. |
| Notas Técnicas | Sistema de notificaciones en Laravel.|
|criterio| Revisión | |
| Independiente |Depende del registro de usuarios. |
| Negociable | Puede ajustarse la frecuencia de envío. |
| Valiosa | Mantiene informado al usuario. |
| Estimable | Estimable en horas/sprints. |
| Pequeña | Puede desarrollarse en un sprint.	 |
| Comprobable | Validable recibiendo notificaciones de prueba.  |

---

# HU013 Multiplataforma (Web y Móvil)

| HU013 | Multiplataforma (Web y Móvil) | Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario quiero poder acceder a la información desde la página web y la app móvil para mayor comodidad y disponibilidad. |
| Criterios de Aceptación | - Plataforma funcional en web y móvil<br>- Diseño responsive<br> |
| Prototipo |Vista adaptable a distintos tamaños de pantalla. |
| Notas Técnicas | API centralizada y diseño responsive con framework frontend.|
|criterio| Revisión | |
| Independiente |Puede implementarse progresivamente.	 |
| Negociable | Puede priorizarse una plataforma primero. |
| Valiosa | Mejora accesibilidad y alcance. |
| Estimable | Estimable en sprints. |
| Pequeña | 	Puede dividirse en fases.	 |
| Comprobable | Validable probando en distintos dispositivos.  |

---

# HU014  Accesibilidad e Inclusión

| HU014 |  Accesibilidad e Inclusión| Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como usuario con discapacidad quiero que la plataforma sea accesible y fácil de navegar para poder informarme y disfrutar de los sitios ecoturísticos.|
| Criterios de Aceptación | - Compatibilidad con lectores de pantalla<br>- Uso de etiquetas ARIA<br>- Contraste adecuado de colores<br> |
| Prototipo |Interfaz accesible con navegación clara.	 |
| Notas Técnicas | Implementación de buenas prácticas de accesibilidad web (WCAG).|
|criterio| Revisión | |
| Independiente | Puede integrarse progresivamente.	 |
| Negociable | Puede ampliarse a más estándares. |
| Valiosa | Promueve inclusión digital.	 |
| Estimable | Estimable en horas/sprints. |
| Pequeña | 	Puede implementarse por mejoras incrementales.		 |
| Comprobable | Validable mediante pruebas de accesibilidad.	  |

---

# HU015 Estadísticas de Visitas

| HU015 |  Estadísticas de Visitas | Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario | Como administrador quiero poder visualizar estadísticas sobre los sitios más visitados y los comentarios para tomar decisiones de promoción.|
| Criterios de Aceptación | - Visualización de métricas<br>- Gráficas de sitios más visitados<br> |
| Prototipo |Panel con gráficas y datos estadísticos.	 |
| Notas Técnicas | Consultas agregadas en base de datos y librería de gráficos.|
|criterio| Revisión | |
| Independiente | Depende del módulo de administración.	 |
| Negociable | Se pueden agregar más métricas. |
| Valiosa | Apoya la toma de decisiones estratégicas.	 |
| Estimable | Estimable en horas/sprints. |
| Pequeña | 	Puede dividirse en fases.		 |
| Comprobable | Validable generando reportes correctos.	  |

---
# HU016 Panel de Administración (CRUD)

| HU016 |  Panel de Administración (CRUD) | Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario |	Como administrador quiero poder gestionar los sitios ecoturísticos desde un panel administrativo para crear, editar, eliminar y visualizar lugares de forma eficiente.|
| Criterios de Aceptación | - Funcionalidades de crear, editar y eliminar<br>- Control de acceso por rol administrador<br> |
| Prototipo |Dashboard administrativo con listado y botones CRUD.	 |
| Notas Técnicas | Implementación CRUD en Laravel con control de permisos.	|
|criterio| Revisión | |
| Independiente | Depende del sistema de autenticación.	 |
| Negociable | 	Puede ampliarse con más funciones. |
| Valiosa | 	Permite gestión eficiente del contenido.	 |
| Estimable | Estimable en horas/sprints. |
| Pequeña | 	Puede dividirse en módulos.		 |
| Comprobable | Validable creando, editando y eliminando registros.	  |

---

# HU017 Agendamiento de Visitas o Reservas

| HU017 | Agendamiento de Visitas o Reservas | Responsable |
|-------|------------------------------------------------------|-------------|
|Elemento| Descripción | |
| Usuario |	Como usuario quiero poder agendar una visita o un hospedaje en los sitios ecoturísticos disponibles para planificar mejor mi viaje.|
| Criterios de Aceptación |- Formulario de reserva funcional<br>- Confirmación de reserva<br>- Registro en base de datos<br> |
| Prototipo | Formulario con fecha, número de personas y botón de confirmar.	 |
| Notas Técnicas | Integración con base de datos y envío de confirmación por correo.|
|criterio| Revisión | |
| Independiente |Depende del módulo de detalle de sitio. |
| Negociable | Puede integrarse con sistema de pagos en el futuro. |
| Valiosa | 	Facilita la planificación del viaje.	 |
| Estimable | 	Estimable en horas/sprints. |
| Pequeña | Puede desarrollarse en un sprint.		 |
| Comprobable | Validable registrando reservas correctamente.	  |

---


|    ID     |     NOMBRE          |                    RESUMEN              |                  RESPONSABLE                                                                                  |
|-----------|---------------------|------------------------------------------|-------------------------------------------------------------------------|
| HU001    |Registro de turistas |Como turista, quiero poder registrarme en la página web y la app móvil para acceder a información personalizada. | Equipo de desarrollo
| HU002     |Visualización de sitios turísticos |Como usuario, quiero poder ver un listado de los sitios ecoturísticos disponibles en Risaralda con sus fotos y descripciones para elegir los que más me interesan. | Equipo de desarrollo
|HU003      |Filtro por categoría |Como usuario, quiero poder filtrar los sitios ecoturísticos por categorías (ríos, montañas, senderismo, reservas naturales) para encontrar más rápido lo que busco. | Equipo de desarrollo
|HU004      |Opciones de inicio de sesión |El usuario puede escoger si quiere iniciar sesión como invitado o registrarse. | Equipo de desarrollo
|HU005      |Contactar Administradores |El usuario puede contactar a los administradores de la pagina o puede dejar un mensaje tanto en la página como por redes sociales.  | Equipo de desarrollo
|HU006      |Detalle del sitio turístico |Como usuario, quiero poder ver la información detallada de un sitio ecoturístico (Tarifas) para planificar mejor mi experiencia. | Equipo de desarrollo
|HU007      |Calificación y comentarios |Como turista, quiero poder calificar y dejar comentarios sobre los sitios ecoturísticos que visité para ayudar a otros usuarios a tomar decisiones. | Equipo de desarrollo 
|HU008      |Ver otros servicios    |Como turista, me gustaría conocer opciones de hospedaje y restaurantes cercanos a mi ubicación deseada, incluyendo sus tarifas correspondientes. | Equipo de desarrollo
|HU009      |Registro de Usuarios |Si el usuario se registra podrá ver más cantidad de lugares. | Equipo de desarrollo
|HU010      |Guardar como favoritos |Como usuario quiero poder guardar algunos de los sitios turísticos como favoritos y así encontrarlos más fácil. | Equipo de desarrollo
|HU011      |Compartir sitios en redes sociales |Como usuario, quiero poder compartir información de los sitios ecoturísticos directamente en mis redes sociales para invitar a otros a conocerlos. | Equipo de desarrollo
|HU012      |Notificaciones personalizadas |El usuario registrado recibirá notificaciones sobre nuevos sitios, eventos o promociones para estar siempre informado. | Equipo de desarrollo
|HU013      |Multiplataforma(Web y Móvil)|Como usuario, quiero poder acceder a la información desde la página web y la app móvil para mayor comodidad y disponibilidad. | Equipo de desarrollo
|HU014      |Accesibilidad e inclusión |Como usuario con discapacidad, quiero que la plataforma sea accesible y fácil de navegar para poder informarme y disfrutar de los sitios ecoturísticos. | Equipo de desarrollo
|HU015      |Estadísticas de visitas |Como administrador de la plataforma, quiero poder visualizar estadísticas sobre los sitios más visitados y los comentarios para tomar decisiones de promoción. | Equipo de desarrollo
|HU016      |Panel de administración (CRUD) |Como administrador, quiero poder gestionar los sitios ecoturísticos desde un panel administrativo para crear, editar, eliminar y visualizar lugares de forma eficiente. | Equipo de desarrollo
|HU017      |Agendamiento de visitas u Reservas |Como usuario, quiero poder agendar una visita o un hospedaje en los sitios ecoturísticos disponibles para planificar mejor mi viaje. | Equipo de desarrollo

---


|Elemento                                |Descripción                                                                                                 |
|----------------------------------------|------------------------------------------------------------------------------------------------------------|
|Registro de turistas                    |Como turista quiero poder registrarme en la pagina web para acceder a información personalizada y guardar mis sitios favoritos.
|                                        |El usuario puede ver el nombre, descripción, imagen y ubicación de cada sitio turístico.
|                                        |El usuario podrá ver la pagina acomodada a la medida de cualquier dispositivo.
|Criterios de aceptación                 |El usuario podrá dirigirse a los diferentes lugares que disponemos en nuestra página de RisaraldaEcoTurismo.
|                                        |El usuario encontrará en la parte superior derecha de la página botones de navegación como lo son: Lugares, Registrarse/Login, Contacto y Reseñas.
|                                        |El usuario podrá añadir a favoritos los lugares turísticos que desee. 
|                                        |Si el usuario tiene algún tipo de discapacidad podrá elegir una opción acorde a su discapacidad.  

---

|Criterio                                |Revisión                                                                                                    |
|----------------------------------------|------------------------------------------------------------------------------------------------------------|
|Independiente                           |Cada sección de la página es independiente pero ciertas secciones trabajan de la mano de otras, esto no afectará otras HU.
|Negociable                              |Se puede negociar como se presentara la información de la página web de EcoTurismo (Contacto, Registro/Login, Reseñas, Lugares).
|Valiosa                                 |La HU es importante para los usuarios que deseen ver, visitar y explorar los lugares turísticos de Risaralda.
|Estimable                               |La HU puede ser desarrollada en un lapso de una semana, también podría requerir de algunos ajustes en ese lapso de tiempo.         
|Pequeña                                 |La HU se puede desarrollar de tal manera que no afecte otras funcionalidades.
|Testeable                               |La HU se puede probar fácilmente utilizando datos de usuarios/clientes y comprobando su correcto despliegue en diferentes dispositivos. 