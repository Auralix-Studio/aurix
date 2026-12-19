# Arquitectura · Aurix

## Aplicación nativa

Aurix está escrita en Kotlin con Jetpack Compose y un sistema de diseño propio. La lógica independiente de Android se prueba en la JVM.

## Motor del editor

Aurix usa sora-editor para dibujar las líneas visibles y un motor propio para resaltar la sintaxis de 50 lenguajes. Incluye autocompletado, diagnósticos locales, un esquema de símbolos y un cliente LSP para conectar servidores de lenguaje.

## Terminal de Aurix

El sistema base viene dentro de la app e incluye Bash, Git y OpenSSH. La terminal usa un pseudoterminal nativo (PTY) y un emulador ANSI propio. Un servicio en primer plano ayuda a mantener las sesiones activas cuando cambias de aplicación.

## Paquetes de Google Play

Al ejecutar `pkg install python`, apt consulta el índice incluido en Aurix y resuelve las dependencias. Si faltan módulos, la app los solicita a Google Play mediante Play Feature Delivery. Aurix comprueba el tamaño y la huella SHA-256 de cada paquete antes de entregarlo a apt para su instalación con dpkg.

## Plugins aislados

Aurix crea un WebView para cada comando de JavaScript y lo destruye al terminar. El plugin carece de acceso directo a la red, al sistema de archivos y a la terminal. Sus permisos determinan si puede leer o modificar el documento abierto o copiar texto al portapapeles.

## Git

La interfaz de Git usa Eclipse JGit para clonar repositorios, comparar cambios, gestionar ramas, guardar cambios temporalmente con stash y fusionar ramas. El resolutor visual permite elegir qué conservar en cada bloque de un conflicto.

## Archivos del proyecto

Puedes trabajar en Home, la carpeta propia de Aurix, o conceder acceso al almacenamiento para abrir carpetas del dispositivo.
