# Nexus KDF

Repositorio con aplicación Android nativa y un subproyecto independiente `termux-kdf-nexus`. La app principal usa Kotlin/Jetpack Compose; el subproyecto Termux contiene un manifiesto y código Java con su propio script de compilación.

## Requisitos
- Android Studio y JDK 17 para la app principal.
- Android SDK Platform 36 / Build Tools 36.
- Gradle compatible con la versión indicada en `gradle/wrapper/gradle-wrapper.properties`.
- Para el subproyecto Termux: Termux y las herramientas Android que documente `termux-kdf-nexus/build-termux.sh`.

## App Android
```bash
./gradlew clean assembleDebug
./gradlew test
./gradlew lint
``
Si falta el wrapper ejecutable o su JAR, regénéralo en Android Studio o usa Gradle instalado.
APK: `app/build/outputs/apk/debug/app-debug.apk`.

## Subproyecto Termux
Revisa primero `termux-kdf-nexus/build-termux.sh` y ejecuta sus instrucciones desde Termux con las dependencias requeridas. No mezcles los artefactos de ese subproyecto con el APK Gradle de `app/`.

## Seguridad y publicación
No subas credenciales ni keystores. Para Release usa variables de entorno y conserva el certificado original de publicación. Verifica cada artefacto en un dispositivo antes de distribuirlo.
