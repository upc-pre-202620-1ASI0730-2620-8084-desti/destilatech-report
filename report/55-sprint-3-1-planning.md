#### 5.2.3. Sprint 3

##### 5.2.3.1. Sprint Planning 3

El Sprint 3 se dedicó a construir la primera versión de la RESTful API de Destilatech (repositorio `destilatech-platform`), con ASP.NET Core, Entity Framework Core y MySQL, y a publicar las versiones 2.0.0 y 2.1.0 de la aplicación web (la 2.1.0 ya consume la API) y una nueva versión de la landing page. La API implementa los siete *bounded contexts* del diseño de software (capítulo IV), incluido el contexto IAM que el Sprint 2 había dejado fuera, y expone 13 de las 14 historias técnicas de la épica EP10, incluidos el servicio simulador de lecturas IoT (US64) y el endpoint de resumen del dashboard (US65). La historia US26 (autenticación) no se incluyó en el sprint y vuelve al Product Backlog. Al cierre del sprint la API está desplegada en Render, con su base de datos MySQL en Railway, y la aplicación web 2.1.0 consume esa API desde Firebase Hosting (sección 5.2.3.7).

**Tabla 23**

*Resumen de la reunión de Sprint Planning 3*

| Sprint # | Sprint 3 |
| :---------- | :------------------------------------------- |
| **Planning Background** | Con la primera versión de la aplicación web publicada en el Sprint 2 y consumiendo un Fake API, el equipo decidió construir la RESTful API real con las historias técnicas de la épica EP10 y, una vez lista, conectar la aplicación web a la API y mejorar la landing page. Los contextos se repartieron según el diseño de software: Shared Kernel, configuración de la API y Alerts & Notifications; Inventory & Stock y Production & Monitoring; Orders & Replenishment y Analytics & Estimations; e IAM y Billing. |
| **Date** | 2026-10-27 |
| **Time** | 03:15 p.m. |
| **Location** | Reunión virtual (Discord y WhatsApp). Durante el sprint, el equipo se coordinó cada dos días por los mismos medios. |
| **Prepared by** | Santiago Atanacio, Jairo Mathias |
| **Attendees** | Fernandez Seer, Mario Alonso; Santiago Atanacio, Jairo Mathias; Almandroz Carbajal, Pierina Marysabel; Condor Sandoval, Jean Pierre |
| **Sprint 2 Review Summary** | La aplicación web se publicó en Firebase Hosting y consume el Fake API publicado en Render, con los perfiles de demostración de productor y comercializador y seis de los siete *bounded contexts*; el contexto IAM quedó fuera del alcance. El Sprint Backlog 2 cerró con las 72 tareas de ingeniería en la lista Done de su tablero de Trello. *Retroalimentación del product owner:* aceptó el incremento como una primera versión navegable de la aplicación web, valoró que pudiera abrirse desde una URL pública con los perfiles de demostración de productor y de comercializador, y pidió priorizar para el Sprint 3 una API con base de datos propia que reemplazara al Fake API, la incorporación del contexto IAM y la definición de la pasarela de pago de la suscripción. |
| **Sprint 2 Retrospective Summary** | Funcionó el reparto por *bounded context*, con una rama `feature/*` por contexto y los commits registrados desde la cuenta de cada integrante (sección 5.2.2.8), y la aplicación web quedó desplegada en Firebase Hosting. A mejorar: las pruebas funcionales no dejaron evidencia en los repositorios, el contexto IAM quedó fuera de la aplicación y la pasarela de pago seguía sin definirse. Para el Sprint 3 se mantuvo el reparto por contexto, se incorporaron IAM y Billing en la API y el pago con Stripe en modo de prueba. |
| **Sprint 3 Goal** | *Our focus is on* giving Destilatech its first RESTful API, so that the data of producers and resellers is kept between sessions and the frontend developers of the team have documented endpoints for every resource that the web app needs. *We believe it delivers* data that is no longer lost when the browser is closed, system-generated alerts and subscription payments to producers and resellers, and the autonomy to build new features on the platform to the frontend developers. *This will be confirmed when* a producer or a reseller finds their batches, inventory and orders after closing and reopening the web app, and a developer of the team starts the platform and its MySQL database with a single command and consumes the endpoints of the 13 technical stories of the sprint from Scalar without help from whoever implemented them. |
| **Sprint 3 Velocity** | 364 horas de trabajo planificadas por el equipo. |
| **Sum of Story Points** | 37 Story Points (13 historias técnicas), más tareas de soporte, de mejora de la aplicación web y de la landing page sin historia de usuario. |
