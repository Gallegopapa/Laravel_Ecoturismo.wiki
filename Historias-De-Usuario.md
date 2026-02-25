<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | NOMBRE | RESUMEN | RESPONSABLE
-- | -- | -- | --
HU001 | Registro de turistas | Como turista, quiero poder registrarme en la página web y la app móvil para acceder a información personalizada. 🔗 Se relaciona con: HU004, HU009, HU010, HU012, HU007 | Equipo Desarrollo
HU002 | Visualización de sitios turísticos | Como usuario, quiero poder ver un listado de los sitios ecoturísticos disponibles en Risaralda con sus fotos y descripciones para elegir los que más me interesan. 🔗 Se relaciona con: HU003, HU006, HU010, HU011 | Equipo Desarrollo
HU003 | Filtro por categoría | Como usuario, quiero poder filtrar los sitios ecoturísticos por categorías (ríos, montañas, senderismo, reservas naturales) para encontrar más rápido lo que busco. 🔗 Depende de: HU002 | Equipo Desarrollo
HU004 | Opciones de inicio de sesión | El usuario puede escoger si quiere iniciar sesión como invitado o registrarse. 🔗 Se relaciona con: HU001 | Equipo Desarrollo
HU005 | Contactar Administradores | El usuario puede contactar a los administradores de la página o dejar un mensaje tanto en la página como por redes sociales. | Equipo Desarrollo
HU006 | Detalle del sitio turístico | Como usuario, quiero poder ver la información detallada de un sitio ecoturístico (Tarifas) para planificar mejor mi experiencia. 🔗 Depende de: HU002 🔗 Se relaciona con: HU007, HU008, HU011, HU017 | Equipo Desarrollo
HU007 | Calificación y comentarios | Como turista, quiero poder calificar y dejar comentarios sobre los sitios ecoturísticos que visité para ayudar a otros usuarios a tomar decisiones. 🔗 Depende de: HU001, HU006 | Equipo Desarrollo
HU008 | Ver otros servicios | Como turista, me gustaría conocer opciones de hospedaje y restaurantes cercanos a mi ubicación deseada, incluyendo sus tarifas correspondientes. 🔗 Depende de: HU006 | Equipo Desarrollo
HU009 | Registro de Usuarios | Si el usuario se registra podrá ver más cantidad de lugares. 🔗 Depende de: HU001 | Equipo Desarrollo
HU010 | Guardar como favoritos | Como usuario quiero poder guardar algunos de los sitios turísticos como favoritos y así encontrarlos más fácil. 🔗 Depende de: HU001, HU002 | Equipo Desarrollo
HU011 | Compartir sitios en redes sociales | Como usuario, quiero poder compartir información de los sitios ecoturísticos directamente en mis redes sociales para invitar a otros a conocerlos. 🔗 Depende de: HU002, HU006 | Equipo Desarrollo
HU012 | Notificaciones personalizadas | El usuario registrado recibirá notificaciones sobre nuevos sitios, eventos o promociones para estar siempre informado. 🔗 Depende de: HU001, HU016 | Equipo Desarrollo
HU013 | Multiplataforma (Web y Móvil) | Como usuario, quiero poder acceder a la información desde la página web y la app móvil para mayor comodidad y disponibilidad. 🔗 Aplica a: Todas las HU | Equipo Desarrollo
HU014 | Accesibilidad e inclusión | Como usuario con discapacidad, quiero que la plataforma sea accesible y fácil de navegar para poder informarme y disfrutar de los sitios ecoturísticos. 🔗 Aplica a: Todas las HU | Equipo Desarrollo
HU015 | Estadísticas de visitas | Como administrador de la plataforma, quiero poder visualizar estadísticas sobre los sitios más visitados y los comentarios para tomar decisiones de promoción. 🔗 Depende de: HU002, HU007, HU016 | Administrador
HU016 | Panel de administración (CRUD) | Como administrador, quiero poder gestionar los sitios ecoturísticos desde un panel administrativo para crear, editar, eliminar y visualizar lugares de forma eficiente. 🔗 Impacta en: HU002, HU006, HU012, HU015 | Administrador
HU017 | Agendamiento de visitas o Reservas | Como usuario, quiero poder agendar una visita o un hospedaje en los sitios ecoturísticos disponibles para planificar mejor mi viaje. 🔗 Depende de: HU006, HU001 | Equipo Desarrollo

</body></html><!--EndFragment-->
</body>
</html>

|Elemento                                |Descripción                                                                                                 |
|----------------------------------------|------------------------------------------------------------------------------------------------------------|
|Registro de turistas                    |Como turista quiero poder registrarme en la pagina web para acceder a información personalizada y guardar mis sitios favoritos.
|                                        |El usuario puede ver el nombre, descripción, imagen y ubicación de cada sitio turístico.
|                                        |El usuario podrá ver la pagina acomodada a la medida de cualquier dispositivo.
|Criterios de aceptación                 |El usuario podrá dirigirse a los diferentes lugares que disponemos en nuestra página de RisaraldaEcoTurismo.
|                                        |El usuario encontrará en la parte superior derecha de la página botones de navegación como lo son: Lugares, Registrarse/Login, Contacto y Reseñas.
|                                        |El usuario podrá añadir a favoritos los lugares turísticos que desee. 
|                                        |Si el usuario tiene algún tipo de discapacidad podrá elegir una opción acorde a su discapacidad.  

|Criterio                                |Revisión                                                                                                    |
|----------------------------------------|------------------------------------------------------------------------------------------------------------|
|Independiente                           |Cada sección de la página es independiente pero ciertas secciones trabajan de la mano de otras, esto no afectará otras HU.
|Negociable                              |Se puede negociar como se presentara la información de la página web de EcoTurismo (Contacto, Registro/Login, Reseñas, Lugares).
|Valiosa                                 |La HU es importante para los usuarios que deseen ver, visitar y explorar los lugares turísticos de Risaralda.
|Estimable                               |La HU puede ser desarrollada en un lapso de una semana, también podría requerir de algunos ajustes en ese lapso de tiempo.         
|Pequeña                                 |La HU se puede desarrollar de tal manera que no afecte otras funcionalidades.
|Testeable                               |La HU se puede probar fácilmente utilizando datos de usuarios/clientes y comprobando su correcto despliegue en diferentes dispositivos. 