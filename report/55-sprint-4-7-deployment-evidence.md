##### 5.2.4.7. Software Deployment Evidence for Sprint Review

En el Sprint 4 las tres partes del producto se publicaron con versiones nuevas: la RESTful API 2.0.0 en Render, la web app 3.0.0 en Firebase Hosting y el website 4.0.0 en GitHub Pages. La web app 3.0.0 requiere el platform 2.0.0, por lo que el platform se despliega primero; el website enlaza al registro de la web app. El platform necesita dos variables de entorno nuevas en Render, `TokenSettings__Secret` (clave con la que se firman los tokens) y `DemoAccounts__Password` (contraseña de las cuentas de demostración), cuyos valores no se guardan en el repositorio ni se muestran en este informe. La base de datos MySQL de Railway se mantiene.

**Tabla 38**

*Servicios de despliegue del Sprint 4*

| Parte | Versión | Servicio | URL |
| :---------- | :----------: | :---------- | :---------- |
| RESTful API (`destilatech-platform`) | 2.0.0 | Render (contenedor Docker, plan gratuito) | <https://destilatech-platform.onrender.com/scalar> |
| Base de datos | — | Railway (MySQL 8.4) | Esquema `destilatech`, sin URL pública de consulta |
| Web app (`destilatech-webapp`) | 3.0.0 | Firebase Hosting | <https://destilatech-webapp.web.app> |
| Website (`destilatech-website`) | 4.0.0 | GitHub Pages | <https://upc-pre-202620-1asi0730-2620-8084-desti.github.io/destilatech-website/> |

**Tabla 39**

*Versiones publicadas en el Sprint 4*

| Repositorio | Versión | Fecha | Pull Request | Commit de la versión | Cambios principales |
| :---------- | :----------: | :----------: | :----------: | :----------: | :---------- |
| `destilatech-platform` | 2.0.0 | 2026-11-25 | #13 (`develop` a `main`) | [`8d1f47e`](https://github.com/upc-pre-202620-1ASI0730-2620-8084-desti/destilatech-platform/commit/8d1f47e) | Registro con contraseña cifrada, tokens JWT y API protegida con `401` y `403`. |
| `destilatech-webapp` | 3.0.0 | 2026-11-27 | #12 (`develop` a `main`) | [`9431ca4`](https://github.com/upc-pre-202620-1ASI0730-2620-8084-desti/destilatech-webapp/commit/9431ca4) | Contexto IAM: registro, inicio y cierre de sesión, rutas protegidas y aviso de la prueba gratuita. |
| `destilatech-website` | 4.0.0 | 2026-11-25 | #5 (`develop` a `main`) | [`4495651`](https://github.com/upc-pre-202620-1ASI0730-2620-8084-desti/destilatech-website/commit/4495651) | Botones «Start 14-day free trial» y «Subscribe» en el encabezado, el pie de página, los segmentos y los planes. |

Las notas de cada versión están en las secciones *Releases* de los repositorios: <https://github.com/upc-pre-202620-1ASI0730-2620-8084-desti/destilatech-platform/releases>, <https://github.com/upc-pre-202620-1ASI0730-2620-8084-desti/destilatech-webapp/releases> y <https://github.com/upc-pre-202620-1ASI0730-2620-8084-desti/destilatech-website/releases>.

**Figura 239**

*Variables de entorno del platform en Render*

<p align="center"><img src="assets/sprint4/deploy-render-env.png" alt="Variables de entorno del platform en Render" width="760"></p>

*Nota.* Captura propia de Render (2026). Los valores de las variables permanecen ocultos.

*Descripción.* Variables de entorno del platform desplegado: los valores de los secretos permanecen ocultos.

**Figura 240**

*Despliegue del platform 2.0.0 en Render*

<p align="center"><img src="assets/sprint4/deploy-render-live.png" alt="Despliegue del platform 2.0.0 en Render" width="760"></p>

*Nota.* Captura propia de Render (2026).

*Descripción.* Despliegue de la versión 2.0.0 del platform en estado *Live* en Render, con el commit de la versión.

**Figura 241**

*Web app 3.0.0 en Firebase Hosting*

<p align="center"><img src="assets/sprint4/deploy-firebase-hosting.png" alt="Web app 3.0.0 en Firebase Hosting" width="760"></p>

*Nota.* Captura propia de https://destilatech-webapp.web.app/login (2026).

*Descripción.* La web app 3.0.0 publicada en Firebase Hosting abre en la vista de inicio de sesión.

**Figura 242**

*Website 4.0.0 en GitHub Pages*

<p align="center"><img src="assets/sprint4/deploy-github-pages.png" alt="Website 4.0.0 en GitHub Pages" width="760"></p>

*Nota.* Captura propia (2026).

*Descripción.* Flujo de GitHub Actions que publicó el website 4.0.0 en GitHub Pages.

**Figura 243**

*Release 2.0.0 del platform*

<p align="center"><img src="assets/sprint4/release-platform-v2.png" alt="Release 2.0.0 del platform" width="760"></p>

*Nota.* Captura propia (2026).

*Descripción.* Release v2.0.0 del platform con sus notas: registro con contraseña cifrada, inicio de sesión con token JWT y API protegida.

**Figura 244**

*Release 3.0.0 de la web app*

<p align="center"><img src="assets/sprint4/release-webapp-v3.png" alt="Release 3.0.0 de la web app" width="760"></p>

*Nota.* Captura propia (2026).

*Descripción.* Release v3.0.0 de la web app con sus notas: inicio de sesión, registro y prueba gratuita.

**Figura 245**

*Release 4.0.0 del website*

<p align="center"><img src="assets/sprint4/release-website-v4.png" alt="Release 4.0.0 del website" width="760"></p>

*Nota.* Captura propia (2026).

*Descripción.* Release v4.0.0 del website con sus notas: botones de prueba gratuita y de suscripción.
