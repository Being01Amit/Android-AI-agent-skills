---
name: automation-test-runner
description: >
  Plans, writes, and maintains automated test suites for Android — covering
  unit, integration, instrumented, UI (Espresso, Compose Testing, UIAutomator),
  screenshot, and end-to-end tests. Trigger this skill when the user asks about
  test automation strategy, "how do I run tests on CI?", "write Espresso tests",
  "run tests on multiple API levels", "screenshot testing", "flaky tests",
  "test coverage report", or "end-to-end Android testing". Also trigger when
  the user shares a user journey or acceptance criteria and needs it translated
  into automated tests, or when a bug is reported and a regression test is
  needed. If the word 'automate' appears near any testing context, trigger this
  skill. IMPORTANT: This skill uses only free, zero-cost tooling — no Firebase
  Test Lab, no paid cloud device farms. All instrumented tests run on
  GitHub-hosted Android emulators via reactivecircus/android-emulator-runner.
---

# Automation Test Runner — Android (100% Free, No Firebase)

## ⚠️ No Firebase Test Lab
This skill deliberately avoids Firebase Test Lab. All instrumented and UI
tests run on **free GitHub-hosted Android emulators** using the
`reactivecircus/android-emulator-runner` action. No account, no quota,
no cost.

## Test Strategy Matrix

| Test type | Scope | Speed | Confidence | Where to run |
|---|---|---|---|---|
| Unit (pure Kotlin) | Class/function | ⚡ Fast | Medium | Local + CI every commit |
| Unit (Robolectric) | Android components, no device | ⚡ Fast | Medium-High | Local + CI every commit |
| Integration (in-process) | Multiple classes | 🟡 Medium | High | CI every commit |
| Instrumented (emulator) | Real Android framework | 🔴 Slow | Very High | CI on PR merge |
| Compose UI | Composable trees | 🟡 Medium | High | CI on PR merge |
| Espresso / UIAutomator | Full app UI on emulator | 🔴 Slow | Very High | CI nightly or on release |
| Screenshot / Golden (Paparazzi) | Visual regression, no device | 🟡 Medium | High | CI on PR merge |
| End-to-End (E2E) | Full user journey on emulator | 🔴 Slowest | Highest | CI nightly |

## Free Instrumented Test Runner — GitHub Actions

```yaml
# Runs connectedAndroidTest on a free GitHub-hosted emulator
instrumented-tests:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-java@v4
      with: { java-version: '17', distribution: 'temurin' }
    - uses: gradle/actions/setup-gradle@v3

    # Enable KVM for hardware acceleration (free on GitHub-hosted runners)
    - name: Enable KVM
      run: |
        echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"' \
          | sudo tee /etc/udev/rules.d/99-kvm4all.rules
        sudo udevadm control --reload-rules
        sudo udevadm trigger --name-match=kvm

    - name: Run instrumented tests
      uses: reactivecircus/android-emulator-runner@v2
      with:
        api-level: 33
        arch: x86_64
        profile: Nexus 6
        emulator-options: -no-snapshot-save -no-window -gpu swiftshader_indirect -noaudio -no-boot-anim
        disable-animations: true
        script: ./gradlew connectedDebugAndroidTest --no-daemon

    - name: Upload reports
      uses: actions/upload-artifact@v4
      if: always()
      with:
        name: test-reports
        path: '**/build/reports/androidTests/'
```

## Free Multi-API Level Matrix
All run on GitHub-hosted `ubuntu-latest` runners — completely free:

| Priority | API level | Android version | Why |
|---|---|---|---|
| P1 | 33 | Android 13 | Current mainstream baseline |
| P1 | 30 | Android 11 | Largest active install base |
| P2 | 28 | Android 9 | Covers `minSdkVersion` floor |
| P3 | 34 | Android 14 | Latest API forward-compat check |

## Screenshot / Golden Image Testing (No Device, No Cost)

Using **Paparazzi** — renders Composables in the JVM, no emulator needed:

```kotlin
// build.gradle.kts
testImplementation("app.cash.paparazzi:paparazzi:1.3.4")
```

```kotlin
class MyScreenshotTest {
    @get:Rule val paparazzi = Paparazzi(
        deviceConfig = DeviceConfig.PIXEL_6,
        theme = "Theme.MyApp"
    )

    @Test fun loginScreen_emptyState() {
        paparazzi.snapshot {
            LoginScreen(uiState = LoginUiState.Empty)
        }
    }
}
```

```bash
# Record goldens locally
./gradlew recordPaparazziDebug

# Verify on CI
./gradlew verifyPaparazziDebug
```

## Espresso / Compose UI Test Examples

```kotlin
@HiltAndroidTest
class LoginScreenTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)
    @get:Rule(order = 1) val composeRule = createAndroidComposeRule<MainActivity>()

    @Test
    fun loginButton_enabledWhenFieldsFilled() {
        composeRule.onNodeWithTag("emailField").performTextInput("user@test.com")
        composeRule.onNodeWithTag("passwordField").performTextInput("secret123")
        composeRule.onNodeWithTag("loginButton").assertIsEnabled()
    }
}
```

## Flaky Test Diagnosis & Fixes

| Symptom | Root cause | Fix |
|---|---|---|
| Passes locally, fails in CI | Race condition / timing | Replace `Thread.sleep()` with `waitUntil { }` |
| Fails only on API 28 | OS behaviour difference | Add `@SdkSuppress(minSdkVersion = 29)` |
| Espresso `NoMatchingViewException` | Animation not disabled | Set `disable-animations: true` in action |

## Test Coverage Reporting (Free — Jacoco)

```bash
./gradlew jacocoTestReport          # HTML + XML reports
./gradlew jacocoTestCoverageVerification   # enforces thresholds
```

Coverage targets:
- New code overall: **≥ 80%**
- UseCases / domain logic: **≥ 90%**
- UI / Composables: **≥ 60%**

## Output Format
1. **Test strategy recommendation** matched to project size
2. **Ready-to-run test code** with imports
3. **Free CI YAML snippet** — emulator-runner based
4. **Coverage gap analysis** — list untested public functions
