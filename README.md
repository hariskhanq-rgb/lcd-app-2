# LCD App 2

Android application repository.

## Build an Android APK

The GitHub Actions workflow builds a debug APK and publishes it as a downloadable artifact.

### Requirements
The complete Android Studio project must be committed to the root of this repository. It should include:
- `gradlew` and the `gradle/wrapper/` directory
- `settings.gradle` or `settings.gradle.kts`
- An Android app module (normally `app/`) with its Gradle build file and source code

### Build and download
1. Push the complete Android Studio project to the `main` branch.
2. Open the **Actions** tab and select **Build Android APK**.
3. Click **Run workflow**, or push a commit to `main`.
4. Wait for the workflow to finish successfully.
5. Open the workflow run and download **LCD-App-2-debug-apk** from **Artifacts**.
6. Extract the downloaded ZIP to get the APK.

This workflow creates a debug APK for testing. A signed release APK requires a release keystore and securely configured GitHub Actions secrets.

## Troubleshooting
If the workflow reports that `gradlew` or Gradle settings are missing, upload the full Android Studio project first. The workflow cannot create an APK from an empty repository or a placeholder CI workflow.
