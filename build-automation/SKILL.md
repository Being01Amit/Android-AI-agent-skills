---
name: build-automation
description: >
  Optimises, debugs, and automates Android Gradle builds. Trigger this skill
  whenever the user mentions slow builds, build failures, Gradle configuration,
  build variants, product flavors, build caching, Kotlin compilation, R8/ProGuard,
  AGP (Android Gradle Plugin) upgrades, version catalogs, multi-module build
  performance, or Gradle task automation. Also trigger for questions like "why
  is my build slow?", "how do I set up build variants?", "configure ProGuard
  for release?", "migrate to version catalogs", "Gradle build scan", or
  "reduce APK/AAB size". Trigger proactively when the user shares a
  `build.gradle` or `build.gradle.kts` file — build files almost always have
  room for improvement.
---

# Build Automation — Android / Gradle

## Build Performance Optimisation Checklist

### Configuration
```kotlin
// gradle.properties — always verify these are set
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configureondemand=true
org.gradle.jvmargs=-Xmx4g -XX:+UseParallelGC
kotlin.incremental=true
kotlin.daemon.jvm.args=-Xmx2g
android.enableR8.fullMode=true
```

### Build Speed Diagnostics
```bash
# Profile a build — opens HTML report
./gradlew assembleDebug --profile

# Gradle build scan (requires build scan plugin)
./gradlew assembleDebug --scan

# List task execution times
./gradlew assembleDebug --info 2>&1 | grep "Task.*took"
```

### Common Speed Wins
| Issue | Fix | Typical saving |
|---|---|---|
| No Gradle cache | Enable `org.gradle.caching=true` | 40–70% on CI |
| Single-module project | Split into feature modules | 30–60% incremental |
| `kapt` annotation processing | Migrate to `ksp` | 20–40% |
| Resource merging bottleneck | Use `vectorDrawables.useSupportLibrary` | 5–15% |
| No parallel execution | `org.gradle.parallel=true` | 10–30% multi-module |
| Debug builds running R8 | Disable R8 for debug | 10–20% |

## Version Catalog (TOML) Migration

```toml
# gradle/libs.versions.toml
[versions]
agp             = "8.5.0"
kotlin          = "2.0.0"
compose-bom     = "2024.06.00"
hilt            = "2.51.1"
retrofit        = "2.11.0"
room            = "2.6.1"

[libraries]
compose-bom             = { group = "androidx.compose", name = "compose-bom", version.ref = "compose-bom" }
compose-ui              = { group = "androidx.compose.ui", name = "ui" }
hilt-android            = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler           = { group = "com.google.dagger", name = "hilt-compiler", version.ref = "hilt" }
retrofit-core           = { group = "com.squareup.retrofit2", name = "retrofit", version.ref = "retrofit" }
room-runtime            = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
room-ktx                = { group = "androidx.room", name = "room-ktx", version.ref = "room" }
room-compiler           = { group = "androidx.room", name = "room-compiler", version.ref = "room" }

[bundles]
compose = ["compose-ui", "compose-material3", "compose-ui-tooling-preview"]
room    = ["room-runtime", "room-ktx"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android      = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
hilt                = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
ksp                 = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

## Build Variants & Product Flavors

```kotlin
// app/build.gradle.kts
android {
    flavorDimensions += listOf("environment", "client")

    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationIdSuffix = ".dev"
            versionNameSuffix = "-dev"
            buildConfigField("String", "BASE_URL", "\"https://api.dev.example.com\"")
        }
        create("staging") {
            dimension = "environment"
            applicationIdSuffix = ".staging"
            buildConfigField("String", "BASE_URL", "\"https://api.staging.example.com\"")
        }
        create("production") {
            dimension = "environment"
            buildConfigField("String", "BASE_URL", "\"https://api.example.com\"")
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            signingConfig = signingConfigs.getByName("release")
        }
        debug {
            isDebuggable = true
            isMinifyEnabled = false
            applicationIdSuffix = ".debug"
        }
    }
}
```

## R8 / ProGuard Rules Guide

```proguard
# ── Retrofit ──────────────────────────────────────────────────────
-keepattributes Signature, InnerClasses, EnclosingMethod
-keepattributes RuntimeVisibleAnnotations, RuntimeVisibleParameterAnnotations
-keepclassmembers,allowshrinking,allowobfuscation interface * {
    @retrofit2.http.* <methods>;
}

# ── Kotlin Serialization ──────────────────────────────────────────
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.AnnotationsKt
-keepclassmembers class kotlinx.serialization.json.* { *** Companion; }

# ── Hilt ──────────────────────────────────────────────────────────
-keep class dagger.hilt.** { *; }
-keepclassmembers class * { @dagger.hilt.* *; }

# ── Room ──────────────────────────────────────────────────────────
-keep class * extends androidx.room.RoomDatabase
-keep @androidx.room.Entity class *

# ── Data classes used for JSON deserialization ────────────────────
# Apply to each DTO package:
-keep class com.example.app.data.model.** { *; }
```

## APK / AAB Size Reduction

```kotlin
android {
    bundle {
        language { enableSplit = true }
        density  { enableSplit = true }
        abi      { enableSplit = true }
    }
    buildTypes.release {
        isShrinkResources = true   // removes unused resources
        isMinifyEnabled   = true   // R8 code shrinking + obfuscation
    }
}
```

Size audit commands:
```bash
# Analyse AAB size by feature
bundletool build-apks --bundle=app-release.aab --output=app.apks
bundletool get-size total --apks=app.apks

# Lint unused resources
./gradlew lintDebug  # check "UnusedResources" rule
```

## Custom Gradle Tasks

```kotlin
// Convention plugin or build.gradle.kts
tasks.register("printVersionName") {
    doLast {
        println("Version: ${android.defaultConfig.versionName}")
    }
}

tasks.register<Copy>("copyApkToOutput") {
    dependsOn("assembleRelease")
    from("build/outputs/apk/release/")
    into("${rootProject.buildDir}/dist/")
    include("*.apk")
}

// Run after every release build automatically
tasks.named("assembleRelease") {
    finalizedBy("copyApkToOutput")
}
```

## AGP Upgrade Checklist
When upgrading Android Gradle Plugin:
- [ ] Check [AGP release notes](https://developer.android.com/build/releases/gradle-plugin)
- [ ] Update `gradle-wrapper.properties` Gradle version to match AGP requirements
- [ ] Migrate deprecated APIs flagged by `./gradlew lint --check GradleDeprecated`
- [ ] Verify `compileSdk` / `targetSdk` still valid for new AGP
- [ ] Run `./gradlew dependencies` to detect resolution conflicts post-upgrade
- [ ] Test all build variants (debug, release, all flavors)

## Output Format When Reviewing Builds
1. **Build health score** across: Speed · Correctness · Maintainability · Size efficiency
2. **Profiling summary** — top 5 slowest tasks if a scan/profile is provided
3. **Prioritised fix list** — quick wins first, then structural changes
4. **Copy-paste ready** Gradle snippets for each fix
5. **Before/after estimate** for build time and APK/AAB size where applicable
