# HU001  Registro de Turistas

| HU001 | Visualización de Sitios Turísticos| Responsable |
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
| HU002 | Registro de Turistas| Responsable |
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