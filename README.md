# Dokka Test Builds

Builds of [Dokka](https://github.com/Kotlin/dokka) from branches of this fork, published as a Maven repository for testing.
They are not official Dokka releases.

## Versions

| Version | Built From |
|---|---|
| `2.3.1-transitive-aggregation.3` | [`transitive-dokka-aggregation`](https://github.com/ianbrandt/dokka/tree/transitive-dokka-aggregation) at `0654c3d2c` |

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

## Enable Transitive Aggregation

The project dependencies of an aggregated subproject are also aggregated if this property is in the `gradle.properties` file of the root project:

```properties
org.jetbrains.dokka.gradle.enableTransitiveAggregation=true
```

It is disabled by default since `2.3.1-transitive-aggregation.3`. It was always enabled in earlier test builds.
The limits are listed in the [documentation on the branch](https://github.com/ianbrandt/dokka/blob/transitive-dokka-aggregation/docs/topics/runners/dokka-gradle.md#aggregate-project-dependencies).
