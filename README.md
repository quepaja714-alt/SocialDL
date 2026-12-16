# SocialDL (prototipo)
Android nativo, Java, yt-dlp mediante youtubedl-android y FFmpeg. Android 7+. Código sin publicidad. No compilado ni probado. Threads depende del motor y no tiene extractor propio integrado. Las otras seis redes dependen de yt-dlp y pueden fallar. No incluye descargas persistentes en segundo plano, historial ni descargas simultáneas. Android 7–9 guarda en el directorio externo privado de la app; Android 10+ en Descargas/SocialDL.

## Compilar sin PC
Crear repositorio GitHub, subir el contenido de esta carpeta (incluida .github), abrir Actions > Build APK > Run workflow. Al finalizar correctamente, descargar el artifact SocialDL-APK, descomprimir e instalar app-debug.apk. Es un APK de depuración. Si falla la resolución de dependencias, revisar las versiones publicadas en https://github.com/yausername/youtubedl-android.

## Licencia
GPL-3.0; las dependencias mantienen sus propias licencias. Descargar solo contenido autorizado.
