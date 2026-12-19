# Política de privacidad de Aurix

Versión 1 · Última actualización: 27 de noviembre de 2026

## 1. Responsable

Auralix Studio (https://aurx.pro) es el responsable de Aurix, el editor de código para Android con identificador pro.auralix.aurix. Contacto: auralix@outlook.es.

## 2. Resumen

Aurix no guarda tus datos en servidores propios, no muestra anuncios y no incluye herramientas de analítica ni de seguimiento. Lo que haces en la aplicación se queda en tu dispositivo, salvo lo que tú mismo envías a servicios de terceros, por ejemplo al subir código a GitHub. No vendemos ni compartimos tus datos.

## 3. Datos que trata la aplicación

• Cuenta de Google o GitHub (nombre, correo o usuario y foto): para iniciar sesión y mostrar tu cuenta. Se guardan solo en el dispositivo.
• Nombre que escribes al registrarte: el que quieras que muestre la app. Se guarda solo en el dispositivo y puedes cambiarlo en Ajustes.
• Token de acceso de GitHub: para clonar repositorios privados y subir cambios. Se guarda en el dispositivo, cifrado con una clave del Android Keystore, y solo se envía a GitHub cuando usas Git, incluida la vista de GitHub de un repositorio (sus forks y pull requests).
• Tus archivos y proyectos: se quedan donde tú los guardes (almacenamiento de la aplicación o carpetas que elijas) y solo salen si tú los subes con Git o los compartes.
• Ajustes (tema, tamaño de letra, idioma…) y el registro de que aceptaste estos términos (versión y fecha): solo en el dispositivo.

## 4. Copias de seguridad

Aurix desactiva la copia de seguridad automática de Android, así que estos datos no se copian a la nube de Google.

## 5. Conexiones a Internet

Aurix solo se conecta cuando una acción tuya lo necesita:
• Inicio de sesión con Google, mediante el sistema de credenciales de Android y los servicios de Google Play, o con GitHub (github.com y api.github.com).
• Git contra los repositorios que tú elijas.
• Si compras Aurix Pro: el pago lo hace Google Play. Para activar el Pro, la app envía el identificador de la compra que da Google Play y un código de tu cuenta de Aurix (un resumen SHA-256, que no revela tu correo ni tu usuario) a un servicio de Auralix Studio en Cloudflare, que pregunta a Google si la compra es válida y responde con un permiso firmado. Ese servicio no guarda nada.
• Si instalas o actualizas paquetes en la terminal (pkg), Google Play los entrega como parte de Aurix (Play Feature Delivery). La app comprueba cada paquete con la lista que viene dentro de la app. Aurix no envía datos tuyos en ese proceso.
• Plugins con permiso de red (por ejemplo el de Claude): solo cuando ejecutas uno de sus comandos, y solo a los servidores que el plugin declara y que ves antes de instalarlo (Claude: api.anthropic.com). Envían lo que el comando necesita, como el texto seleccionado o el archivo abierto, con tu propia clave, que se guarda cifrada en el teléfono. Ese servicio trata los datos según su propia política.
Lo que descargues o ejecutes desde la terminal (paquetes, dependencias) lo decides tú y va directamente al servicio que elijas. Esos servicios pueden ver, como mínimo, tu dirección IP.

## 6. Permisos

• Internet: para las acciones descritas.
• Acceso a todos los archivos (opcional): para abrir y editar proyectos en carpetas del dispositivo y que Git y la terminal trabajen con ellos. Puedes usar Aurix sin concederlo, con su carpeta propia.
• Notificaciones y servicio en primer plano: para avisarte de que hay sesiones de terminal activas en segundo plano y permitirte detenerlas.
• En Android 10 y anteriores, el acceso al almacenamiento usa los permisos clásicos de lectura y escritura.

## 7. Terceros

Al iniciar sesión con Google o con GitHub, esos servicios tratan tus datos según sus propias políticas de privacidad. Si instalas Aurix desde Google Play, Google puede tratar datos según su política. Las licencias de los componentes de terceros están en Ajustes, Legal, Licencias de código abierto.

## 8. Base legal y tus derechos

Tratamos estos datos solo para que la app funcione (ejecución del servicio que pides). Como los datos se guardan en tu dispositivo y no en servidores nuestros, ejerces tus derechos de acceso, rectificación y supresión tú mismo:
• Acceso y rectificación: tu nombre y tu cuenta se ven y se cambian en Ajustes.
• Supresión: cerrar sesión en Ajustes borra del dispositivo la cuenta y el token guardados; desinstalar la aplicación borra todos sus datos y su carpeta propia. Los archivos que guardaste en otras carpetas se quedan donde están, porque son tuyos.
• Portabilidad: tus archivos están en el dispositivo en formatos normales.
Aurix no crea cuentas propias: no hay datos tuyos en servidores de Auralix Studio que borrar. Para los datos que tengan Google o GitHub, usa sus propias herramientas. Si crees que tus derechos no se respetan, puedes escribirnos y también acudir a la autoridad de protección de datos de tu país (en Perú, la Autoridad Nacional de Protección de Datos Personales, según la Ley N.º 29733).

## 9. Menores

Aurix está dirigida a personas de 18 años o más y no recopilamos datos de menores a sabiendas. Si crees que un menor la usa, escríbenos.

## 10. Esta web y los avisos

La web de Aurix (https://aurix.aurx.pro/) se aloja en GitHub Pages y, en las páginas de descargas e historial, consulta la API pública de GitHub. No incluye formularios de cuenta, cookies de seguimiento, analítica ni anuncios. GitHub recibe las solicitudes de navegación.

## 11. Cambios y contacto

Si esta política cambia, se publicará aquí la versión nueva con su fecha, y si el cambio es importante la app te lo avisará. Para consultas sobre privacidad escribe a auralix@outlook.es. No envíes contraseñas, tokens ni código privado por correo.


---

# Aurix Privacy Policy

Version 1 · Last updated: November 27, 2026

## 1. Controller

Auralix Studio (https://aurx.pro) is responsible for Aurix, the Android code editor with application ID pro.auralix.aurix. Contact: auralix@outlook.es.

## 2. Summary

Aurix does not keep your data on servers of its own, shows no ads and includes no analytics or tracking tools. What you do in the app stays on your device, except what you yourself send to third-party services, for example when you push code to GitHub. We do not sell or share your data.

## 3. Data the app handles

• Google or GitHub account (name, email or username and photo): to sign you in and show your account. Stored only on the device.
• The name you enter when you register: whatever you want the app to show. Stored only on the device and you can change it in Settings.
• GitHub access token: to clone private repositories and push changes. Stored on the device, encrypted with an Android Keystore key, and sent only to GitHub when you use Git, including a repository's GitHub view (its forks and pull requests).
• Your files and projects: they stay where you save them (the app storage or folders you choose) and leave only if you push them with Git or share them.
• Settings (theme, font size, language…) and the record that you accepted these terms (version and date): only on the device.

## 4. Backups

Aurix turns off Android automatic backup, so this data is not copied to Google cloud.

## 5. Internet connections

Aurix connects only when an action of yours needs it:
• Signing in with Google, through the Android credential system and Google Play services, or with GitHub (github.com and api.github.com).
• Git against the repositories you choose.
• If you buy Aurix Pro: Google Play handles the payment. To turn Pro on, the app sends the purchase identifier that Google Play gives and a code for your Aurix account (a SHA-256 digest that does not reveal your email or user name) to an Auralix Studio service on Cloudflare, which asks Google whether the purchase is valid and replies with a signed permission. That service stores nothing.
• If you install or upgrade packages in the terminal (pkg), Google Play delivers them as part of Aurix (Play Feature Delivery). The app checks each package against the list that comes inside the app. Aurix sends none of your data in that process.
• Plugins with network permission (for example the Claude plugin): only when you run one of their commands, and only to the servers the plugin declares and you see before installing it (Claude: api.anthropic.com). They send what the command needs, such as the selected text or the open file, with your own key, which is stored encrypted on the phone. That service handles the data under its own policy.
What you download or run from the terminal (packages, dependencies) is your decision and goes directly to the service you choose. Those services can see, at a minimum, your IP address.

## 6. Permissions

• Internet: for the actions above.
• All files access (optional): to open and edit projects in device folders and let Git and the terminal work with them. You can use Aurix without granting it, using its own folder.
• Notifications and foreground service: to tell you that terminal sessions are running in the background and let you stop them.
• On Android 10 and earlier, storage access uses the classic read and write permissions.

## 7. Third parties

When you sign in with Google or GitHub, those services process your data under their own privacy policies. If you install Aurix from Google Play, Google may process data under its policy. Third-party component licenses are in Settings, Legal, Open-source licenses.

## 8. Legal basis and your rights

We process this data only to make the app work (performing the service you request). Because the data is stored on your device and not on our servers, you exercise your rights of access, rectification and erasure yourself:
• Access and rectification: your name and account are shown and changed in Settings.
• Erasure: signing out in Settings deletes the saved account and token from the device; uninstalling the app deletes all its data and its own folder. Files you saved in other folders stay where they are, because they are yours.
• Portability: your files are on the device in ordinary formats.
Aurix creates no accounts of its own: there is no data of yours on Auralix Studio servers to delete. For data held by Google or GitHub, use their own tools. If you believe your rights are not being respected you can write to us and also contact the data protection authority in your country (in Peru, the National Authority for Personal Data Protection, under Law No. 29733).

## 9. Children

Aurix is intended for people aged 18 or over and we do not knowingly collect data from minors. If you believe a minor is using it, write to us.

## 10. This website and notices

The Aurix website (https://aurix.aurx.pro/) is hosted on GitHub Pages and, on the downloads and history pages, queries the public GitHub API. It has no account forms, tracking cookies, analytics or ads. GitHub receives the browsing requests.

## 11. Changes and contact

If this policy changes, the new version will be published here with its date, and if the change is significant the app will tell you. For privacy questions write to auralix@outlook.es. Do not send passwords, tokens or private code by email.
