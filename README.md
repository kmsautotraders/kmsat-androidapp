# KMS AUTO TRADERS

Official Android application repository for **KMS AUTO TRADERS**, built with Kotlin and Jetpack Compose (Material 3).

## Project Structure

- `app/src/main/java/com/example/` — Kotlin source files and Compose UI theme (`ui/theme/`)
- `app/src/main/res/` — Android resources, strings, themes, and drawables
- `app/build.gradle.kts` — App module Gradle configuration and dependencies
- `gradle/libs.versions.toml` — Centralized dependency version catalog
- `.env.example` — Environment variable template for local configuration

## Brand Assets & Setup

- **Official Logo:** Place the official **KMS AUTO TRADERS** logo asset in `app/src/main/res/drawable/` so it can be referenced as a single reusable resource across the app.
- **Secrets & API Keys:** Never commit real keys or credentials. Copy `.env.example` to `.env` for local use or configure keys through the **Secrets** panel in Google AI Studio.

## Building & Testing

```bash
# Build debug APK
gradle assembleDebug

# Run local unit and Robolectric tests
gradle :app:testDebugUnitTest
```

## Security & Version Control

Files ignored by `.gitignore` (and not pushed to GitHub) include:
- `.env` and `local.properties`
- `debug.keystore` and any release `.jks`/`.keystore` files
- `.gradle/`, `.kotlin/`, `build/`, and IDE configuration caches
