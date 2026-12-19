# Aurix

[Web de Aurix](https://aurix.aurx.pro/) · [Documentación](https://aurix.aurx.pro/docs.html) · [Privacidad](https://aurix.aurx.pro/privacy.html) · [Términos](https://aurix.aurx.pro/terms.html)

Aurix es el editor de código para Android de Auralix Studio. Se distribuye exclusivamente por Google Play. Está en prueba cerrada y aún no se ha publicado para todo el público. La web no ofrece descargas directas. Cuando la ficha sea pública, añade su enlace a [Descargas](downloads.html).

## Funciones

- Editor con resaltado para 50 lenguajes, Git, GitHub y plugins de JavaScript aislados.
- La terminal de Aurix incluye el sistema base dentro de la aplicación. `pkg` instala paquetes que Google Play entrega como módulos bajo demanda mediante Play Feature Delivery.
- Aurix Pro añade el depurador para Python y Node.js, el editor dividido, el minimapa y más de dos pestañas de terminal simultáneas. Se activa en la misma aplicación mediante suscripción o pago único con Google Play.
- Sin anuncios ni analíticas.

## Estructura y mantenimiento

- `index.html`, `about.html`, `downloads.html` y `changelog.html` presentan el producto, la disponibilidad y el historial público.
- `docs.html` reúne las guías de instalación, arquitectura, preguntas frecuentes, solución de problemas y licencias. Mantén el contenido de cada guía sincronizado con su archivo en `docs/`.
- `privacy.html` y `terms.html` contienen las versiones en español e inglés. Revisa también `PRIVACY.md`, `TERMS.md` y la declaración de seguridad de los datos en Play Console si cambia el tratamiento de datos.
- `style.css`, `ui.js` y `assets/` contienen los estilos, la interfaz y los recursos locales.

Sirve esta carpeta con un servidor HTTP para revisar el sitio. Conserva el HTML de una línea, los enlaces internos relativos y las URL canónicas bajo https://aurix.aurx.pro/. El generador externo de Webs no forma parte de este repositorio. Antes de regenerar el sitio, sincroniza allí los textos y las plantillas para evitar que se recuperen las descargas antiguas.

## Pruebas y publicación

Ejecuta `python scripts/test_prepare_site.py`. GitHub Pages despliega desde `main` mediante `.github/workflows/pages.yml`. El flujo se activa al actualizar la rama, de forma manual o al publicar una versión estable en GitHub.

`scripts/prepare_site.py` prepara los archivos públicos en `_site` y todavía valida y copia `version.json` si existe en la última publicación estable. Las páginas de inicio, descargas e historial muestran contenido estático y no consultan ese manifiesto.

El código de la app se mantiene en un repositorio privado. Mantén sus carpetas y su historial fuera de este repositorio.
