# Live Sampler 0.1 — prototipo Android
Abrir esta carpeta en Android Studio con JDK 17, SDK 35 y conexión para descargar Gradle/AGP. Build > Build APK(s). No se incluye Gradle wrapper ni APK. Importar un SF2 PCM de 16 bits desde el selector. Motor Java AudioTrack experimental, no FluidSynth/Oboe. Incluye teclado multitáctil, presets, zonas de nota/velocidad (velocidad fija 100), afinación, loops básicos, volumen y octavas. No implementa moduladores SF2, ADSR completa, estéreo, efectos, MIDI externo, SF3 ni combis. No se ha compilado ni probado en Android; no apto todavía para conciertos. Límite de entrada 96 MB, consumo RAM superior al tamaño del archivo. No incluye muestras ni código de PICOY.

## Compilación automática en GitHub
1. Crea un repositorio privado en https://github.com/new.
2. Descomprime el ZIP y sube todo su contenido a la raíz del repositorio, incluyendo `.github/workflows/android.yml` (si el explorador oculta `.github`, activa archivos ocultos o crea el archivo desde GitHub).
3. Abre Actions > Compilar Live Sampler APK > Run workflow.
4. Cuando termine correctamente, descarga el artefacto LiveSampler-APK y extrae LiveSampler.apk.
5. Instala la APK de depuración en Android. El prototipo no está probado y su firma de depuración no es para publicación.
