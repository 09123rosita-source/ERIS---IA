# ERIS IA — Proyecto Android (base nativa)

Esta carpeta contiene una base Android Studio que conserva la interfaz carmesí/dorada existente y la carga dentro de WebView.

## Preferencias configuradas
- Voz: español latino (es-MX), usando Text-to-Speech instalado en el teléfono.
- Personalidad: equilibrada.
- Activación: botón en pantalla y modo experimental «Oye ERIS».
- Alarmas: AlarmManager + notificación del sistema.
- YouTube Music: abre la aplicación si está instalada; no controla canciones directamente todavía.

## Cómo compilar en Android Studio
1. Descarga y extrae `ERIS_IA_Android.zip`.
2. En Android Studio, elige **Open** y selecciona la carpeta `ERIS_IA_Android`.
3. Espera a que termine **Gradle Sync**. Usa JDK 17 y Android SDK 35.
4. Conecta tu Android con depuración USB activada o usa un emulador.
5. Pulsa **Run** para instalar la app de prueba.
6. Para crear el APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
7. El APK de depuración aparecerá en `app/build/outputs/apk/debug/app-debug.apk`.

## Permisos y límites importantes
- La primera vez, concede micrófono y notificaciones.
- Para alarmas exactas, Android puede pedir autorización especial de «Alarmas y recordatorios».
- El botón de voz abre el reconocimiento de voz del teléfono en español latino y coloca lo reconocido en el chat; las respuestas siguen siendo demostrativas hasta conectar un backend de IA.
- «Oye ERIS» usa un servicio de micrófono en primer plano con notificación persistente. Es experimental: el reconocedor del teléfono puede interrumpir sesiones, consumir batería o no permitir escucha continua en ciertos modelos/versiones. No equivale a un hotword nativo de bajo consumo.
- La voz usa voces españolas disponibles en el dispositivo; el código intenta elegir una voz marcada como femenina, pero Android no garantiza que todos los teléfonos tengan la misma voz.
- El chat todavía muestra respuestas de demostración. Para respuestas reales se necesita conectar un backend de IA seguro; nunca se debe incluir una clave privada dentro del HTML o APK.
- La integración directa con YouTube Music está pendiente de las capacidades y permisos que ofrezca oficialmente la aplicación. Por ahora se abre YouTube Music.

## Estructura
- `app/src/main/assets/index.html`: interfaz original con panel de alarmas y activación.
- `MainActivity.kt`: WebView, voz TTS, puente JavaScript, permisos y acceso a YouTube Music.
- `AlarmReceiver.kt`: notificación de alarma.
- `HotwordService.kt`: detección experimental de «Oye ERIS».


## Compilar desde GitHub usando solo el teléfono
El proyecto incluye un flujo de GitHub Actions (`.github/workflows/android.yml`):
1. Sube todos los archivos de esta carpeta a un repositorio GitHub (no subas solo el ZIP dentro del repositorio).
2. Abre la pestaña **Actions** del repositorio.
3. Entra en **Construir APK de ERIS IA** y pulsa **Run workflow** si no se inició automáticamente.
4. Cuando termine en verde, abre la ejecución y descarga el artefacto **ERIS-IA-APK-debug**.
5. Extrae el ZIP del artefacto y abre `app-debug.apk` en Android para instalarlo. Android puede pedir permitir instalación desde esa fuente.

El APK debug sirve para pruebas. No es una versión publicada en Play Store ni está firmada para distribución.
