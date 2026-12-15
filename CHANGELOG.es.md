# Historial de Cambios (Changelog)

Todos los cambios notables de este proyecto se documentarán en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto se adhiere al [Versionamiento Semántico](https://semver.org/spec/v2.0.0.html).

## [v1.0.4] - 2026-12-01
### Agregado
- **Compartir Archivos Nativos (`Device::shareFile()`):** Se añadió `Device::shareFile(string $path, string $mime = '*/*', string $title = 'Compartir'): bool` en `src/Phphone/Device.php` para compartir archivos locales (`.html`, `.pdf`, `.sqlite`, etc.) mediante el menú nativo del sistema (WhatsApp, Google Drive, Telegram, Descargas, etc.).
- **Soporte FileProvider en Android:** Se configuró `androidx.core.content.FileProvider` en `AndroidManifest.xml` con `res/xml/file_paths.xml` (`<files-path name="app_files" path="." />`) y se implementó el handler `/api/shareFile` en `KieWebServer.kt` y `MainActivity.kt` usando `Intent.ACTION_SEND` con `FLAG_GRANT_READ_URI_PERMISSION`.
- **Soporte en iOS:** Se implementó `/api/shareFile` en `ViewController.swift` usando `URL(fileURLWithPath:)` y `UIActivityViewController`.

## [v1.0.3] - 2026-11-05
### Agregado
- **Navegación Predictiva y Gestos de Retroceso Modernos en Android:** Se incorporó `android:enableOnBackInvokedCallback="true"` y el registro nativo de `OnBackInvokedDispatcher` en `MainActivity.kt` para Android 13+ (API 33 a Android 16+). Los gestos del sistema delegan automáticamente al historial del WebView (`canGoBack()` -> `goBack()`) con cierre limpio al vaciar el stack.
- **Documentación de Navegación en SPAs:** Guía y recomendaciones de buenas prácticas para el manejo de `pushState` vs `replaceState` ante gestos nativos de retroceso.
- **Notificaciones Push FCM:** Acumulación dinámica de notificaciones en Android, reemplazo por `tag`/`id`, agrupación tipo WhatsApp por `group`/`thread_id` y soporte nativo para **Respuesta Directa (Direct Reply)** con la clave `"reply": true`.
- **Navegación Fluida:** Soporte para `SingleTop` en intents de notificación, evitando reinicios de la app y recargas de splash al tocar avisos.
- Pipeline de GitHub Actions para compilaciones automáticas.

## [v1.0.2] - 2026-09-14
### Seguridad & Conformidad
- **Refuerzo de ATS (App Transport Security) en iOS:** Se reemplazó el permiso global inseguro `NSAllowsArbitraryLoads = true` por `NSAllowsLocalNetworking` y excepciones estrictas acotadas a `localhost` y `127.0.0.1`. Garantiza el cumplimiento total de las directrices de revisión de Apple App Store manteniendo la comunicación con el motor PHP embebido.

## [v1.0.0] - 2026-07-22
### Agregado
- **CLI de Phphone**: Herramienta de consola global e inteligente para la gestión de proyectos (`create`, `run`, `build`, `setup`, `config`, etc).
- **Soporte Android**: Integración total con JNI, embebiendo un motor ligero de PHP 8.4 corriendo en C++.
- **Soporte iOS**: Integración total con XcodeGen y puentes Swift para ejecutar PHP 8.4 de forma nativa.
- **Hot Reload**: Recarga en vivo automática cuando cambian archivos PHP/JS/CSS (`phphone run`).
- **Comando Setup**: Generación automática de Íconos de App y Splash Screens (`phphone setup`).
- **Comando Config**: Manejo de configuración nativa (Bloqueo de orientación, prevención de pellizco para zoom).
- **Guías de Diseño**: Mejores prácticas de UI/UX documentadas (Márgenes de Safe Area, prevención de Overscroll).

### Modificado
- Refactorización del motor base para interceptar todo el tráfico de red localmente, eliminando problemas de CORS.
- Migración de scripts de Gradle a Kotlin DSL (`build.gradle.kts`) para un manejo de dependencias moderno.

