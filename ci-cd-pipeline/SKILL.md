---
name: ci-cd-pipeline
description: >
  Designs, reviews, debugs, and optimises CI/CD pipelines for Android projects.
  Trigger this skill whenever the user mentions GitHub Actions, GitLab CI,
  Bitrise, CircleCI, Fastlane, Jenkins, Google Play Internal App Sharing,
  or any pipeline/workflow YAML file. Also trigger when the user asks
  "how do I automate my Android release?", "my pipeline is failing",
  "set up CD to Play Store", "how do I sign my APK/AAB in CI?",
  "cache Gradle in CI", or "distribute my APK to testers". Trigger proactively
  when a user is setting up a new Android project that clearly lacks automation
  — don't wait to be asked. This skill covers the full delivery lifecycle:
  PR checks → test gates → build → sign → distribute → promote to production.
  Does NOT use Firebase Test Lab or Firebase App Distribution — uses only
  free, zero-cost tools.
---

# CI/CD Pipeline — Android

## Integrated Pipeline Architecture (Cost-Free focus)

| Stage | Action | Success Criteria | Failure Action |
|---|---|---|---|
| **Gate** | Lint & Format Check | Zero warnings/errors | Block PR |
| **Verify** | Unit & Integration Tests | 100% pass rate | Block PR |
| **Artifact** | Build Debug/Release APK/AAB | Build completes successfully | Notify Team |
| **Sign** | Code Signing (jarsigner/apksigner) | Signature verified | Halt deployment |
| **Distribute**| GitHub Releases / Artifacts | Upload status 200 OK | Notify Team |

## Free CI/CD Service Templates

### GitHub Actions (Standard Android Build)
```yaml
name: Android CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: gradle
      - name: Grant execute permission for gradlew
        run: chmod +x gradlew
      - name: Run Lint & Tests
        run: ./gradlew lint test
      - name: Build Debug APK
        run: ./gradlew assembleDebug
      - name: Upload APK as Artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/app-debug.apk
```

### Fastlane (Open Source Automation)
```ruby
lane :distribute_to_testers do
  gradle(task: "assemble", build_type: "Debug")
  # Use free distribution: GitHub Release or direct artifact upload
  puts "Build successful! Download binary from CI artifacts."
end
```

## Signing & Secret Management (Free)
1. **Repository Secrets**: Store `.jks` as Base64.
2. **Local Integration**: Ensure `signingConfigs` are only applied to release builds.
3. **Artifact Retention**: Use CI's native artifact storage (90 days on GitHub) for tester distribution.

## Optimization Checkpoints
- [ ] **Dependency Caching**: Cache `~/.gradle` to save runner minutes.
- [ ] **JUnit Reports**: Publish XML reports as artifacts for debugging.
- [ ] **Parallel Execution**: Enable `--parallel` to speed up multi-module builds.

## Output Format
1. Assessment of current automation gap.
2. Ready-to-use YAML configuration (Free tools only).
3. Secret management instructions.
