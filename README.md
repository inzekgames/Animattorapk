# Estudio de animación: Él y Ella — Android

Este repositorio contiene el HTML original del estudio dentro de `www/index.html` y la configuración para compilar un APK de prueba con Capacitor y GitHub Actions.

## Generar el APK

1. Crea un repositorio en GitHub.
2. Sube **todo el contenido** de este ZIP a la raíz del repositorio (incluida la carpeta oculta `.github`).
3. Abre la pestaña **Actions**.
4. Selecciona **Generar APK Android** y pulsa **Run workflow**. También se compila al subir cambios a `main`.
5. Cuando termine correctamente, abre la ejecución y descarga el artefacto `Estudio-El-y-Ella-APK`.
6. Dentro encontrarás `app-debug.apk`, que puedes descargar e instalar en tu Android.

## Notas

- El APK generado es de depuración para pruebas, no una versión firmada para Google Play.
- El identificador Android es `com.estudioanimacion.elyella`.
- Se conserva el HTML original. No se ha reescrito la lógica del editor.
- La compatibilidad de grabación, selección de archivos y exportación de video debe probarse en el teléfono real: depende de las funciones que soporte Android System WebView y de los permisos del dispositivo.
- Si el flujo de compilación falla, abre el registro de GitHub Actions y comparte el error para corregirlo.
