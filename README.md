# BatteryGuard AI Android
Native Java Android client for the existing virtual ESP32. Android 8+.

## Build APK without installing Android Studio
1. Create a separate GitHub repository (e.g. BatteryGuard-Mobile). Keep this project at its root.
2. Extract this ZIP. Upload its contents, including the hidden `.github/workflows/android.yml` directory, to the repository. Git CLI is recommended: `git init`, `git add .`, `git commit -m "Initial Android app"`, `git branch -M main`, `git remote add origin YOUR_REPOSITORY_URL`, `git push -u origin main`.
3. Open Actions > Build Android APK > Run workflow (or use the automatic push build).
4. Open the successful run, download artifact BatteryGuard-AI-APK, extract app-debug.apk, and install on Android. Allow installation from the chosen source if prompted. Debug signing is for testing only.

## Test
Start https://wokwi.com/projects/482462069210654721. Open app, wait for MQTT and ESP32 Online. Check Dashboard, Graphs, Faults and Device. Send a virtual fault, confirm Wokwi LED and reported scenario. Reset and export CSV. Stop Wokwi and verify stale indication after 10 seconds.

## Notes
Uses direct MQTT TCP port 1883, same topics as existing website. Public unauthenticated unencrypted broker: simulation only; anyone can publish, and all clients share commands. No physical battery control. Foreground/in-app alerts only; no guaranteed background operation. Model flags are device-reported; timing is simulated. No fabricated telemetry. History is in memory (600 samples), clears on simulation time rollback. CSV uses Android document picker. No credentials needed. Build and device tests have not been run in the generation environment. Gradle 8.9 / AGP 8.7.3 / Java 17 / SDK 35. Local build if these are installed: `gradle :app:assembleDebug`.
