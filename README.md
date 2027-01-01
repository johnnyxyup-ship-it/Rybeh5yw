# Rudeus Boss – Phase 1

Fabric mod for Minecraft **1.21.11**, using **Fabric Loader**, **Fabric API**, **GeckoLib**, and **Java 21**.

## Automatic JAR builds

GitHub Actions is configured in `.github/workflows/build.yml`.

To start a build, add the complete Gradle project to the repository root (the files `build.gradle`, `settings.gradle`, `gradlew`, `gradle/`, and `src/`) or upload the project ZIP to the repository. Push the changes to `main`. The workflow also supports a manual run from the **Actions → Build Rudeus Boss → Run workflow** page.

The workflow:
1. Sets up Java 21.
2. Finds the Gradle project in the repository root or extracts a ZIP containing it.
3. Runs `./gradlew --no-daemon clean build`, which compiles and remaps the Fabric mod.
4. Publishes `Rudeus-Boss-Phase-1.jar` as the artifact **Rudeus-Boss-Phase-1-Minecraft-1.21.11**.

Download the JAR from the successful workflow run under **Actions → Artifacts**.

## Current repository state

The build workflow is installed, but this repository currently has no mod source files or source ZIP in it. A build will start once you push the project or its ZIP to the repository. The source archive uploaded in the chat is not automatically copied into GitHub.
