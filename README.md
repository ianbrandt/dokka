# Dokka Test Builds

Builds of [Dokka](https://github.com/Kotlin/dokka) from branches of this fork, published as a Maven repository for testing.
They are not official Dokka releases.

## Versions

| Version | Built From |
|---|---|
| `2.3.1-transitive-aggregation.2` | [`transitive-dokka-aggregation`](https://github.com/ianbrandt/dokka/tree/transitive-dokka-aggregation) at `407e7b377` |
| `2.3.1-transitive-aggregation.1` | [`transitive-dokka-aggregation`](https://github.com/ianbrandt/dokka/tree/transitive-dokka-aggregation) at `8b823004d` |

## Use a Build in a Gradle Project

`<version>` is a version from the table above.

1. Add the repository in `settings.gradle.kts`, for plugins and for dependencies:

   ```kotlin
   pluginManagement {
       repositories {
           maven("https://raw.githubusercontent.com/ianbrandt/dokka/maven-repo") {
               content { includeGroupByRegex("""org\.jetbrains\.dokka.*""") }
           }
           gradlePluginPortal()
       }
   }

   dependencyResolutionManagement {
       repositories {
           maven("https://raw.githubusercontent.com/ianbrandt/dokka/maven-repo") {
               content { includeGroupByRegex("""org\.jetbrains\.dokka.*""") }
           }
           mavenCentral()
       }
   }
   ```

   - The Dokka Gradle Plugin downloads the Dokka generator as a dependency of the project, so the repository is needed in both blocks.
   - If the repositories of the project are declared in its build scripts, add the repository there instead of in `dependencyResolutionManagement`.

2. Set the version of the Dokka Gradle Plugin:

   ```kotlin
   plugins {
       id("org.jetbrains.dokka") version "<version>"
   }
   ```

   - If the plugin is a dependency of `buildSrc` or of an included build with build logic, set the version of `org.jetbrains.dokka:dokka-gradle-plugin` there.
