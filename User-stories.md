# HU001  Tourist Registration

| HU001 | Tourist Registration | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a tourist I want to be able to register on the website and mobile app to access personalized information. |
| Acceptance Criteria | - Registration with mandatory data validation<br>- Email confirmation<br>- Tourist role assignment<br>- Clear error messages |
| Prototype | Login screen with username and password fields. |
| Technical Notes | Field validation, Laravel integration, token-based password recovery via email, responsive interface. |
| Criteria | Review | |
| Independent | Does not depend on other modules, can be implemented autonomously. |
| Negotiable | Form fields can be adjusted according to requirements. |
| Valuable | Enables personalized access to the platform. |
| Estimable | Development effort can be calculated in hours/sprints. |
| Small | Can be implemented in one sprint. |
| Testable | Verifiable through successful registration tests and error validation. |

---

# HU002  Ecotourism Sites Listing

| HU002 | Ecotourism Sites Listing | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to view a list of available ecotourism sites in Risaralda with their photos and descriptions to choose the ones I am most interested in. |
| Acceptance Criteria | - Visible listing with image, name and description<br>- Data loaded from database<br>- Mobile-responsive design |
| Prototype | Card-based view with image, name, short description and "View more" button. |
| Technical Notes | Database query via Laravel, result pagination, REST API. |
| Criteria | Review | |
| Independent | Can function without mandatory registration. |
| Negotiable | Visual design can be modified. |
| Valuable | Allows exploring and selecting tourist destinations. |
| Estimable | Effort can be calculated in hours/sprints. |
| Small | Can be developed in one sprint. |
| Testable | Verifiable by checking that data is displayed correctly. |

---

# HU003 Filter by Category

| HU003 | Filter by Category | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to filter ecotourism sites by categories (rivers, mountains, hiking, nature reserves) to find what I'm looking for faster. |
| Acceptance Criteria | - Functional category filter<br>- Dynamic listing update<br>- Ability to combine filters |
| Prototype | Dropdown menu or category buttons visible above the listing. |
| Technical Notes | Filter implementation in backend queries with Laravel and dynamic parameters. |
| Criteria | Review | |
| Independent | Does not depend on other modules. |
| Negotiable | Categories can be added or modified. |
| Valuable | Improves user browsing experience. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be implemented in one sprint. |
| Testable | Verifiable by applying filters and checking correct results. |

---

# HU004 Login Options

| HU004 | Login Options | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to choose whether to log in as a guest or register. |
| Acceptance Criteria | - Guest access option<br>- Visible registration option<br>- Feature restrictions for guests |
| Prototype | Initial screen with "Continue as guest" and "Register" buttons. |
| Technical Notes | Role and permission control via middleware in Laravel. |
| Criteria | Review | |
| Independent | Can be implemented without depending on other modules. |
| Negotiable | The flow can be modified according to requirements. |
| Valuable | Facilitates quick access to the system. |
| Estimable | Can be calculated in hours/sprints. |
| Small | Implementable in one sprint. |
| Testable | Verifiable by testing both access types. |

---

# HU005 Contact Administrators

| HU005 | Contact Administrators | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to contact the page administrators or leave a message both on the website and through social media. |
| Acceptance Criteria | - Functional contact form<br>- Mandatory field validation<br>- Successful message submission<br>- Visible social media links |
| Prototype | Form with name, email and message fields, along with social media icons. |
| Technical Notes | SMTP mail service integration, backend validations in Laravel. |
| Criteria | Review | |
| Independent | Does not depend on other modules. |
| Negotiable | The contact method can be adjusted. |
| Valuable | Improves communication between users and administrators. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be implemented in one sprint. |
| Testable | Verifiable through message submission testing. |

---

# HU006 Ecotourism Site Detail

| HU006 | Ecotourism Site Detail | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to view detailed information about an ecotourism site (rates) to better plan my experience. |
| Acceptance Criteria | - Full information display<br>- Visible location<br>- Image gallery available |
| Prototype | Individual site page with expanded description and gallery. |
| Technical Notes | ID-based query from database with Laravel. |
| Criteria | Review | |
| Independent | Depends on the site listing module. |
| Negotiable | More informational data can be added. |
| Valuable | Allows better planning of the visit. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be developed in one sprint. |
| Testable | Verifiable by checking that data loads correctly. |

---

# HU007 Ratings and Comments

| HU007 | Ratings and Comments | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a tourist I want to be able to rate and leave comments about the ecotourism sites I visited to help other users make decisions. |
| Acceptance Criteria | - Star rating system<br>- Comment input field<br>- Only registered users can comment |
| Prototype | Comments section below the site detail. |
| Technical Notes | User-site relationship in database, active session validation. |
| Criteria | Review | |
| Independent | Depends on user registration. |
| Negotiable | Number of comments can be limited. |
| Valuable | Fosters interaction and trust. |
| Estimable | Estimable in hours/sprints. |
| Small | Implementable in one sprint. |
| Testable | Verifiable by publishing and viewing comments. |

---

# HU008 View Other Services

| HU008 | View Other Services | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a tourist I want to know about lodging and restaurant options near my desired location, including their corresponding rates. |
| Acceptance Criteria | - Lodging and restaurant listing<br>- Rate display<br>- Visible location |
| Prototype | Additional section with nearby service cards. |
| Technical Notes | Relational database and possible map integration. |
| Criteria | Review | |
| Independent | Can be developed as an additional module. |
| Negotiable | Can be integrated with external services. |
| Valuable | Expands available tourist information. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be divided into subtasks. |
| Testable | Verifiable by displaying services correctly. |

---

# HU009 User Registration

| HU009 | User Registration | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to register in order to view a greater number of available locations on the platform. |
| Acceptance Criteria | - Restricted access to additional content<br>- Mandatory registration validation |
| Prototype | Message indicating the need to register to access more content. |
| Technical Notes | Role-based permission control in Laravel. |
| Criteria | Review | |
| Independent | Depends on the authentication module. |
| Negotiable | Can be extended to memberships. |
| Valuable | Encourages registration on the platform. |
| Estimable | Estimable in hours/sprints. |
| Small | Implementable in one sprint. |
| Testable | Verifiable by restricting content for guests. |

---

# HU010 Save as Favorites

| HU010 | Save as Favorites | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to save some tourist sites as favorites to find them more easily. |
| Acceptance Criteria | - Visible save button<br>- Accessible favorites list<br>- Database persistence |
| Prototype | Heart icon or "Save" button. |
| Technical Notes | Intermediate user-site pivot table in database. |
| Criteria | Review | |
| Independent | Depends on authentication. |
| Negotiable | Option to remove favorites can be added. |
| Valuable | Improves personalized experience. |
| Estimable | Estimable in hours/sprints. |
| Small | Implementable in one sprint. |
| Testable | Verifiable by saving and retrieving favorites. |

---

# HU011 Share Sites on Social Media

| HU011 | Share Sites on Social Media | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to share ecotourism site information directly on my social media to invite others to visit them. |
| Acceptance Criteria | - Visible share button<br>- Correct redirect to selected social network<br> |
| Prototype | Social media buttons on the site detail page. |
| Technical Notes | Integration with social media sharing API. |
| Criteria | Review | |
| Independent | Can be developed as an additional module. |
| Negotiable | Can be extended to more social networks. |
| Valuable | Increases platform visibility. |
| Estimable | Estimable in hours/sprints. |
| Small | Implementable in one sprint. |
| Testable | Verifiable by testing successful sharing. |

---

# HU012 Personalized Notifications

| HU012 | Personalized Notifications | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a registered user I want to receive notifications about new sites, events or promotions to stay always informed. |
| Acceptance Criteria | - Notifications visible in the user account<br>- Optional email delivery<br> |
| Prototype | Bell icon with notification listing. |
| Technical Notes | Notification system in Laravel. |
| Criteria | Review | |
| Independent | Depends on user registration. |
| Negotiable | Delivery frequency can be adjusted. |
| Valuable | Keeps the user informed. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be developed in one sprint. |
| Testable | Verifiable by receiving test notifications. |

---

# HU013 Cross-Platform (Web and Mobile)

| HU013 | Cross-Platform (Web and Mobile) | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to access information from both the website and the mobile app for greater convenience and availability. |
| Acceptance Criteria | - Platform functional on web and mobile<br>- Responsive design<br> |
| Prototype | Adaptive view for different screen sizes. |
| Technical Notes | Centralized API and responsive design with frontend framework. |
| Criteria | Review | |
| Independent | Can be implemented progressively. |
| Negotiable | One platform can be prioritized first. |
| Valuable | Improves accessibility and reach. |
| Estimable | Estimable in sprints. |
| Small | Can be divided into phases. |
| Testable | Verifiable by testing on different devices. |

---

# HU014  Accessibility and Inclusion

| HU014 | Accessibility and Inclusion | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user with a disability I want the platform to be accessible and easy to navigate so I can get information and enjoy the ecotourism sites. |
| Acceptance Criteria | - Screen reader compatibility<br>- Use of ARIA labels<br>- Adequate color contrast<br> |
| Prototype | Accessible interface with clear navigation. |
| Technical Notes | Implementation of web accessibility best practices (WCAG). |
| Criteria | Review | |
| Independent | Can be integrated progressively. |
| Negotiable | Can be extended to more standards. |
| Valuable | Promotes digital inclusion. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be implemented through incremental improvements. |
| Testable | Verifiable through accessibility testing. |

---

# HU015 Visit Statistics

| HU015 | Visit Statistics | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As an administrator I want to be able to view statistics about the most visited sites and comments to make promotion decisions. |
| Acceptance Criteria | - Metrics visualization<br>- Charts of most visited sites<br> |
| Prototype | Dashboard with charts and statistical data. |
| Technical Notes | Aggregated database queries and charting library. |
| Criteria | Review | |
| Independent | Depends on the administration module. |
| Negotiable | More metrics can be added. |
| Valuable | Supports strategic decision-making. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be divided into phases. |
| Testable | Verifiable by generating correct reports. |

---

# HU016 Administration Panel (CRUD)

| HU016 | Administration Panel (CRUD) | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As an administrator I want to be able to manage ecotourism sites from an administrative panel to create, edit, delete and display locations efficiently. |
| Acceptance Criteria | - Create, edit and delete functionalities<br>- Access control by administrator role<br> |
| Prototype | Administrative dashboard with listing and CRUD buttons. |
| Technical Notes | CRUD implementation in Laravel with permission control. |
| Criteria | Review | |
| Independent | Depends on the authentication system. |
| Negotiable | Can be extended with more features. |
| Valuable | Enables efficient content management. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be divided into modules. |
| Testable | Verifiable by creating, editing and deleting records. |

---

# HU017 Visit and Reservation Scheduling

| HU017 | Visit and Reservation Scheduling | Owner |
|-------|------------------------------------------------------|-------------|
| Element | Description | |
| User | As a user I want to be able to schedule a visit or lodging at available ecotourism sites to better plan my trip. |
| Acceptance Criteria | - Functional booking form<br>- Booking confirmation<br>- Database record<br> |
| Prototype | Form with date, number of people and confirm button. |
| Technical Notes | Database integration and confirmation email delivery. |
| Criteria | Review | |
| Independent | Depends on the site detail module. |
| Negotiable | Can be integrated with a payment system in the future. |
| Valuable | Facilitates trip planning. |
| Estimable | Estimable in hours/sprints. |
| Small | Can be developed in one sprint. |
| Testable | Verifiable by correctly recording reservations. |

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