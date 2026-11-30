##### 5.2.4.8. Team Collaboration Insights during Sprint

En el Sprint 4 los cuatro integrantes registraron commits desde su propia cuenta en los tres repositorios, con Conventional Commits y una rama `feature/*` por repositorio, entre el 24 y el 27 de noviembre de 2026. La tabla resume los commits únicos de la sección 5.2.4.4 por integrante y por repositorio; los commits de integración (*merge*) de los Pull Requests no se cuentan.

**Tabla 40**

*Commits del Sprint 4 por integrante y por repositorio*

| Team Member (Last Name, First Name) | GitHub Username | destilatech-platform | destilatech-webapp | destilatech-website | Total |
| :---------- | :---------- | :----------: | :----------: | :----------: | :----------: |
| Fernandez Seer, Mario Alonso | MrBaru | 3 | 2 | 1 | 6 |
| Santiago Atanacio, Jairo Mathias | Msa-ware | 4 | 4 | 2 | 10 |
| Almandroz Carbajal, Pierina Marysabel | pierinaaa29 | 4 | 3 | 1 | 8 |
| Condor Sandoval, Jean Pierre | jeanpcs | 3 | 2 | 1 | 6 |
| **Total** | | **14** | **11** | **5** | **30** |

**Aportes por integrante.** Fernandez Seer, Mario Alonso, desarrolló el *middleware* de autorización de solicitudes, la protección de los endpoints de Production & Monitoring con la firma de las solicitudes del simulador IoT y la lectura de los secretos desde el entorno en Docker; en la web app, las vistas de registro e inicio de sesión y el enlace de los términos; y en el website, los estilos de los botones. Santiago Atanacio, Jairo Mathias, agregó los paquetes de seguridad y el endpoint de tokens, protegió los endpoints de Alerts y de Analytics, integró las ramas y publicó las versiones 2.0.0, 3.0.0 y 4.0.0; en la web app, la sesión con el interceptor del token, la guardia de rutas y el inicio de sesión del script de datos de demostración; y en el website, los textos de la prueba gratuita. Almandroz Carbajal, Pierina Marysabel, desarrolló la emisión y la validación de los tokens JWT, el *pipeline* de IAM con la seguridad Bearer en OpenAPI y la protección de Orders & Replenishment; en la web app, el cliente de la API de IAM con los comandos de registro e inicio de sesión y el menú de cuenta; y en el website, los botones del encabezado y del pie de página. Condor Sandoval, Jean Pierre, desarrolló el cifrado y la verificación de las contraseñas y la protección de Billing y de Inventory & Stock; en la web app, el *store* de IAM y el aviso de la prueba con la vista de planes al terminar; y en el website, los botones de cada segmento y de cada plan.


**Figura 246**

*Pulse de GitHub del platform (22 al 29 de noviembre de 2026)*

<p align="center"><img src="assets/sprint4/insights-platform-pulse.png" alt="Pulse de GitHub del platform (22 al 29 de noviembre de 2026)" width="600"></p>

*Nota.* Captura de GitHub Insights (2026).

*Descripción.* Periodo de una semana: 2 Pull Requests integradas (#12 y #13) y ninguna incidencia. Sin contar los *merges*, 4 autores enviaron 14 commits a `main` y a todas las ramas; en `main` cambiaron 77 archivos, con 2060 adiciones y 43 eliminaciones. El gráfico *Top committers* muestra los commits de los cuatro integrantes y la sección de versiones, la publicación de la versión 2.0.0.

**Figura 247**

*Contributors de GitHub del platform*

<p align="center"><img src="assets/sprint4/insights-platform-contributors.png" alt="Contributors de GitHub del platform" width="600"></p>

*Nota.* Captura de GitHub Insights (2026).

*Descripción.* Commits por semana a `main`, sin contar los *merges*, desde fines de octubre hasta el 28 de noviembre de 2026: pierinaaa29 con 152 commits, Msa-ware con 136, Jean-pcs con 83 y MrBaru con 16. La barra de la semana del 23 de noviembre corresponde al Sprint 4. Jean-pcs es la cuenta con la que Condor Sandoval, Jean Pierre, registró sus commits del Sprint 3; en el Sprint 4 usó su cuenta jeanpcs, que GitHub todavía no suma en esta vista.

**Figura 248**

*Pulse de GitHub de la web app (29 de octubre al 29 de noviembre de 2026)*

<p align="center"><img src="assets/sprint4/insights-webapp-pulse.png" alt="Pulse de GitHub de la web app (29 de octubre al 29 de noviembre de 2026)" width="600"></p>

*Nota.* Captura de GitHub Insights (2026).

*Descripción.* Periodo de un mes: 13 Pull Requests integradas y ninguna incidencia. Sin contar los *merges*, 4 autores enviaron 61 commits a `main` y a todas las ramas; en `main` cambiaron 73 archivos, con 1943 adiciones y 802 eliminaciones, y se publicaron 5 versiones, la última la 3.0.0.

**Figura 249**

*Contributors de GitHub de la web app*

<p align="center"><img src="assets/sprint4/insights-webapp-contributors.png" alt="Contributors de GitHub de la web app" width="600"></p>

*Nota.* Captura de GitHub Insights (2026).

*Descripción.* Commits por semana a `main`, sin contar los *merges*, entre el 29 de agosto y el 28 de noviembre de 2026: Msa-ware con 104 commits, jeanpcs con 55, pierinaaa29 con 48 y MrBaru con 42. La barra de la semana del 23 de noviembre corresponde al contexto IAM del Sprint 4.

**Figura 250**

*Pulse de GitHub del website (29 de octubre al 29 de noviembre de 2026)*

<p align="center"><img src="assets/sprint4/insights-website-pulse.png" alt="Pulse de GitHub del website (29 de octubre al 29 de noviembre de 2026)" width="600"></p>

*Nota.* Captura de GitHub Insights (2026).

*Descripción.* Periodo de un mes: 4 Pull Requests integradas y ninguna incidencia. Sin contar los *merges*, 4 autores enviaron 21 commits a `main` y a todas las ramas; en `main` cambiaron 19 archivos, con 401 adiciones y 312 eliminaciones. La sección de versiones muestra las cinco publicaciones del website, la última la 4.0.0.

**Figura 251**

*Contributors de GitHub del website*

<p align="center"><img src="assets/sprint4/insights-website-contributors.png" alt="Contributors de GitHub del website" width="600"></p>

*Nota.* Captura de GitHub Insights (2026).

*Descripción.* Commits por semana a `main`, sin contar los *merges*, entre el 29 de agosto y el 28 de noviembre de 2026: Msa-ware con 31 commits, jeanpcs con 11, pierinaaa29 con 10 y MrBaru con 10. La barra de la semana del 23 de noviembre corresponde a los botones de prueba gratuita y de suscripción del Sprint 4.
