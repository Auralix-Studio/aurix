# Licencias · Aurix

## Aplicación y marca

Aurix es un producto de Auralix Studio. La publicación de esta web no concede una licencia sobre el código de la aplicación. El nombre y el logotipo de Aurix pertenecen a Auralix Studio.

## Terminal de Aurix y paquetes

El sistema base incluido en la app contiene apt, Bash, coreutils, Git, OpenSSH y otras herramientas. Tanto estos programas y sus bibliotecas como los paquetes que instala `pkg` mediante módulos de Google Play conservan sus licencias originales, entre ellas GPL-2.0, GPL-3.0, LGPL-2.1, LGPL-3.0, MIT, BSD y Apache-2.0. Los avisos se conservan en `usr/share/doc/<paquete>/` y `usr/share/LICENSES`.

La infraestructura de compilación de [aurix-packages](https://github.com/Auralix-Studio/aurix-packages), derivada de [termux-play-store/termux-packages](https://github.com/termux-play-store/termux-packages) y [termux/termux-packages](https://github.com/termux/termux-packages), y [termux-exec para Play](https://github.com/termux-play-store/termux-exec) usan Apache-2.0.

## Oferta de código fuente

El código fuente completo correspondiente al sistema base y a los paquetes de `pkg` está disponible gratis durante al menos tres años desde la distribución de cada versión de la app. Las [publicaciones de aurix-packages](https://github.com/Auralix-Studio/aurix-packages/releases) indican el commit exacto con las recetas y los parches. El archivo `build.sh` de cada paquete indica dónde obtener las fuentes originales.

En Ajustes → Licencias de código abierto encontrarás la etiqueta exacta del sistema base y los textos completos de las licencias. También puedes solicitar una copia del código fuente a [auralix@outlook.es](mailto:auralix@outlook.es).

## Editor y Git

Aurix usa [sora-editor 0.24.7](https://github.com/Rosemoe/sora-editor) sin modificar, bajo LGPL-2.1. El código fuente corresponde a la etiqueta `0.24.7`. Para usar una versión modificada de la biblioteca, escribe a [auralix@outlook.es](mailto:auralix@outlook.es).

- [Eclipse JGit 5.13.3](https://www.eclipse.org/jgit) — EDL-1.0 (BSD-3-Clause).
- [JavaEWAH 1.1.13](https://github.com/lemire/javaewah) — Apache-2.0.
- [SLF4J API 1.7.30](https://www.slf4j.org) — MIT (© 2004–2017 QOS.ch).

## Bibliotecas y servicios

[Jetpack Compose y AndroidX](https://developer.android.com) (Activity, Lifecycle, DataStore, Credentials y otras bibliotecas), [Kotlin](https://kotlinlang.org), kotlinx.coroutines, [Okio](https://square.github.io/okio), JetBrains annotations, JSpecify y Guava ListenableFuture se distribuyen bajo Apache-2.0.

El inicio de sesión con Google usa Android Credential Manager y Google Play services conforme a los [términos de Google](https://policies.google.com/terms).

## Iconos, tipografías y marcas

Los iconos de archivos y lenguajes proceden de [Material Icon Theme 5.41.0](https://github.com/material-extensions/vscode-material-icon-theme), bajo licencia MIT (© 2025 Material Extensions).

Las tres tipografías se distribuyen bajo SIL Open Font License 1.1 (OFL-1.1).

- Geist Mono (© 2024 The Geist Project Authors).
- Schibsted Grotesk (© 2023 The Schibsted-Grotesk Project Authors).
- Unbounded (© 2022 The Unbounded Project Authors).

Android, Google, Google Play, GitHub y los logotipos de lenguajes son marcas de sus respectivos titulares. Aurix no está afiliada a ellos.
