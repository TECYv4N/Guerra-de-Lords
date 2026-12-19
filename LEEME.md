# Guerra de Lords para Android

Proyecto de Android Studio que empaqueta el juego (`app/src/main/assets/index.html`) dentro de una app con WebView.
Los puntajes se guardan en el propio teléfono.

## Opción A: Android Studio
1. Instala Android Studio y abre esta carpeta (File > Open).
2. Espera a que termine la sincronización de Gradle.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. El archivo queda en `app/build/outputs/apk/debug/app-debug.apk`.

## Opción B: sin instalar nada (GitHub Actions)
1. Crea un repositorio en GitHub y sube el contenido de esta carpeta (incluida `.github`).
2. En la pestaña Actions, ejecuta "Build APK" (Run workflow).
3. Al terminar, descarga el artefacto `GuerraDeLords-apk` y descomprímelo: ahí está `app-debug.apk`.

## Instalar en el teléfono
Copia el APK al teléfono, ábrelo y permite "instalar apps de origen desconocido" si te lo pide.
El APK es de depuración (firmado con la clave de debug), sirve para uso personal.

## Controles táctiles
- Arrastra el dedo sobre la arena para mover tu escudo.
- Mantén el botón ATRAPAR (debajo de la arena) para atrapar la bola; suéltalo para dispararla.
- Toca la arena para empezar o pasar a la siguiente ronda.
