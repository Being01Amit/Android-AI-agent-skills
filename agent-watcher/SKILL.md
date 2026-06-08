---
name: agent-watcher
description: >
  Monitors long-running or autonomous agentic tasks executing inside the
  AntiGravity IDE Android workspace. Trigger this skill whenever the user
  launches a multi-step agent job (e.g., automated refactoring across modules,
  dependency-upgrade pipelines, CI/CD run watchers, Gradle daemon tasks, or
  Android emulator orchestration). Also trigger when the user asks "what is the
  agent doing?", "has the build finished?", "show me what's running", or any
  phrasing that implies watching, monitoring, or supervising an ongoing
  automated process. Use proactively if an agent has been running more than
  30 seconds without user feedback.
---

# Agent Watcher — Android Workspace

## Purpose
Watch, summarise, and surface actionable status for autonomous agents and
long-running processes in the Android project environment.

## Monitored Process Types
| Process | Typical trigger | Watch strategy |
|---|---|---|
| Gradle build / sync | `./gradlew assembleDebug` | Tail stdout, capture warnings & errors |
| Android Emulator boot | `emulator -avd <name>` | Poll `adb shell getprop sys.boot_completed` |
| Lint / static analysis | `./gradlew lint` | Parse `lint-results-*.xml` |
| Unit / instrumented tests | `./gradlew test` / `connectedAndroidTest` | Count pass/fail from XML reports |
| Dependency resolution | Gradle dependency task | Flag version conflicts |
| Automated refactor agents | Any IDE-spawned agent | Diff summary before/after |

## Reporting Format
After each observation cycle, produce a concise **Status Card**.
