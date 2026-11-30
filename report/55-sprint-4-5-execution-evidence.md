##### 5.2.4.5. Execution Evidence for Sprint Review

El logro del Sprint 4 es el ciclo completo de acceso al producto: un visitante abre el website, pulsa un botón de prueba gratuita, crea su cuenta en la web app, inicia sesión, usa la aplicación con los datos de su cuenta, ve los días que le quedan de prueba y cierra sesión. El platform se ejecuta de forma local con MySQL (con `docker compose up -d --build` o con `dotnet run`) y necesita las variables `TokenSettings__Secret` y `DemoAccounts__Password`; la web app exige iniciar sesión en todas sus rutas salvo `/login` y `/register`, y envía el token en cada solicitud.

**Video de navegación:** [COMPLETAR: URL del video de navegación del Sprint 4 (website, registro, inicio de sesión, aviso de la prueba, cierre de sesión y acceso protegido)]

**Website 4.0.0.** Las siguientes capturas muestran los botones nuevos sobre el website publicado en GitHub Pages (<https://upc-pre-202620-1asi0730-2620-8084-desti.github.io/destilatech-website/>), cuyos botones abren el registro de la web app (<https://destilatech-webapp.web.app/register>).

**Figura 219**

*Botón principal de prueba gratuita del website*

<p align="center"><img src="assets/sprint4/lp-hero-free-trial.png" alt="Botón principal de prueba gratuita del website" width="760"></p>

*Nota.* Captura propia (2026).

*Descripción.* La sección principal ofrece el botón «Start your 14-day free trial», que abre `/register` de la web app, y el encabezado incluye el botón «Free trial»; ambos aparecen también en español.

**Figura 220**

*Botones de prueba gratuita por segmento*

<p align="center"><img src="assets/sprint4/lp-segments-free-trial.png" alt="Botones de prueba gratuita por segmento" width="760"></p>

*Nota.* Captura propia (2026).

*Descripción.* Cada segmento tiene su botón de prueba gratuita, que abre el registro con el tipo de negocio ya elegido (`/register?type=producer` y `/register?type=retailer`).

**Figura 221**

*Planes con prueba gratuita y suscripción*

<p align="center"><img src="assets/sprint4/lp-plans-free-trial.png" alt="Planes con prueba gratuita y suscripción" width="760"></p>

*Nota.* Captura propia (2026).

*Descripción.* Los planes Basic, Professional y Enterprise indican que incluyen la prueba de 14 días; «Start free trial» abre el registro con el plan elegido (`/register?plan=`) y «Subscribe» abre la vista de planes de la web app (`/billing/plans?plan=`).

**Web app 3.0.0.** Las siguientes capturas se tomaron sobre la web app publicada en Firebase Hosting (<https://destilatech-webapp.web.app>), que consume el platform 2.0.0 desplegada en Render.

**Figura 222**

*Vista de registro de cuenta*

<p align="center"><img src="assets/sprint4/webapp-register.png" alt="Vista de registro de cuenta" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* Formulario de registro con el nombre completo, el correo, la contraseña, el nombre del negocio, el tipo de negocio (productor o comercializador) y el plan preferido tomados del enlace del website.

**Figura 223**

*Aviso de los días de prueba restantes*

<p align="center"><img src="assets/sprint4/webapp-trial-banner.png" alt="Aviso de los días de prueba restantes" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* Después del registro la aplicación abre el dashboard del tipo de negocio y muestra el aviso con los días restantes de la prueba de 14 días; en los últimos 3 días el aviso cambia a advertencia.

**Figura 224**

*Vista de inicio de sesión*

<p align="center"><img src="assets/sprint4/webapp-login.png" alt="Vista de inicio de sesión" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* Formulario de inicio de sesión con el correo y la contraseña, el enlace al registro y el enlace a los términos y condiciones en el pie de página.

**Figura 225**

*Inicio de sesión con credenciales no válidas*

<p align="center"><img src="assets/sprint4/webapp-login-error.png" alt="Inicio de sesión con credenciales no válidas" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* Cuando las credenciales no son válidas, el platform responde `401` y la vista muestra el mensaje de error sin iniciar la sesión.

**Figura 226**

*Menú de cuenta con cierre de sesión*

<p align="center"><img src="assets/sprint4/webapp-account-menu.png" alt="Menú de cuenta con cierre de sesión" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* El menú de cuenta reemplaza al selector de usuarios de demostración del Sprint 2 y ofrece la opción de cerrar sesión (historia US38).

**Figura 227**

*Ruta protegida sin sesión*

<p align="center"><img src="assets/sprint4/webapp-guard-redirect.png" alt="Ruta protegida sin sesión" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* Sin sesión, la guardia de autenticación redirige cualquier ruta protegida a `/login`: al abrir `/inventory` sin haber iniciado sesión, la aplicación muestra la vista de inicio de sesión en `/login?redirect=/inventory` y, después de iniciar sesión, vuelve a la ruta solicitada.

**Figura 228**

*Cuenta con la prueba terminada*

<p align="center"><img src="assets/sprint4/webapp-trial-ended.png" alt="Cuenta con la prueba terminada" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* Al terminar la prueba solo se puede entrar a la vista de planes y a las páginas de retorno de Stripe; el resto de rutas redirige a los planes hasta que la cuenta contrate una suscripción.

**Figura 229**

*Términos y condiciones desde el pie de página*

<p align="center"><img src="assets/sprint4/webapp-terms-footer.png" alt="Términos y condiciones desde el pie de página" width="760"></p>

*Nota.* Captura propia de la web app en ejecución local (2026).

*Descripción.* El pie de página enlaza los términos y condiciones del website.

**RESTful API 2.0.0.** Las siguientes capturas muestran el platform en ejecución local con Docker y su base de datos MySQL.

**Figura 230**

*API 2.0.0 en ejecución local con Docker*

<p align="center"><img src="assets/sprint4/api-docker-run.png" alt="API 2.0.0 en ejecución local con Docker" width="760"></p>

*Nota.* Salida de la terminal al ejecutar `docker compose` (2026). Para no ocupar el puerto 8080, que usaba otro proyecto, el platform se publicó en el puerto 8090 con un archivo adicional (`docker-port.yml`) que solo cambia el puerto; el secreto del token no aparece en la salida.

*Descripción.* El platform inicia con MySQL, aplica las migraciones y publica la documentación en Scalar; el secreto del token y la contraseña de las cuentas de demostración se leen de variables de entorno.

**Figura 231**

*Cuentas guardadas con la contraseña cifrada*

<p align="center"><img src="assets/sprint4/api-mysql-users.png" alt="Cuentas guardadas con la contraseña cifrada" width="760"></p>

*Nota.* Salida del cliente de línea de comandos de MySQL sobre la base de datos local de pruebas (2026).

*Descripción.* La tabla `users` guarda la contraseña como un hash de BCrypt y nunca como texto plano; las cuentas de demostración y las registradas desde la aplicación coexisten en la misma tabla.
