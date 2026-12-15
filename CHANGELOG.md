# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.4] - 2026-12-01
### Added
- **Native File Sharing (`Device::shareFile()`):** Added `Device::shareFile(string $path, string $mime = '*/*', string $title = 'Compartir'): bool` in `src/Phphone/Device.php` to share local files (`.html`, `.pdf`, `.sqlite`, etc.) through the native OS share sheet (WhatsApp, Google Drive, Telegram, Downloads, etc.).
- **Android FileProvider Support:** Configured `androidx.core.content.FileProvider` in `AndroidManifest.xml` with `res/xml/file_paths.xml` (`<files-path name="app_files" path="." />`) and implemented the `/api/shareFile` bridge handler in `KieWebServer.kt` and `MainActivity.kt` using `Intent.ACTION_SEND` with `FLAG_GRANT_READ_URI_PERMISSION`.
- **iOS File Sharing Support:** Implemented `/api/shareFile` in `ViewController.swift` using `URL(fileURLWithPath:)` and `UIActivityViewController`.

## [v1.0.3] - 2026-11-05
### Added
- **Predictive Back Navigation & Modern Android Gesture Support:** Added `android:enableOnBackInvokedCallback="true"` and registered native `OnBackInvokedDispatcher` in `MainActivity.kt` for Android 13+ (API 33 to Android 16+). Native gestures automatically delegate to the WebView history stack (`canGoBack()` -> `goBack()`) with graceful exit on empty history.
- **Documentation for SPA Navigation:** Added dedicated section explaining `pushState` vs `replaceState` and back gesture handling for single-page applications.
- **FCM Push Notifications:** Dynamic Android notification accumulation, replacement via `tag`/`id`, WhatsApp-style bundling via `group`/`thread_id`, and native **Direct Reply** support via `"reply": true`.
- **Seamless Navigation:** `SingleTop` activity intent handling for push notifications to prevent app re-initialization and splash screen reload.
- GitHub Actions pipeline for automated builds.

## [v1.0.2] - 2026-09-14
### Security & Compliance
- **iOS App Transport Security (ATS) Hardening:** Replaced global `NSAllowsArbitraryLoads = true` with granular `NSAllowsLocalNetworking` and domain exceptions strictly for `localhost` and `127.0.0.1`. Ensures full compliance with Apple App Store Review Guidelines while maintaining embedded PHP runtime communication.

## [v1.0.0] - 2026-07-22
### Added
- **Phphone CLI**: Intelligent global command-line tool for project management (`create`, `run`, `build`, `setup`, `config`, etc).
- **Android Support**: Full integration with JNI, embedding a lightweight PHP 8.4 engine running in C++.
- **iOS Support**: Full integration with XcodeGen and Swift bridges to run PHP 8.4 natively.
- **Hot Reload**: Automatic live reloading when PHP/JS/CSS files change (`phphone run`).
- **Setup Command**: Automated generation of App Icons and Splash Screens (`phphone setup`).
- **Config Command**: Native configuration handling (Orientation lock, Pinch-to-zoom prevention).
- **Design Guides**: Implemented UI/UX best practices in documentation (Safe Area padding, Overscroll prevention).

### Changed
- Refactored core engine to intercept all network traffic locally, removing CORS issues.
- Migrated Gradle scripts to Kotlin DSL (`build.gradle.kts`) for modern dependency management.

