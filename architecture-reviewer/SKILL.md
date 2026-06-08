---
name: architecture-reviewer
description: >
  Reviews and critiques the high-level architecture of Android projects. Trigger
  this skill whenever the user asks for a design review, wants feedback on their
  layer/module structure, mentions patterns like MVVM, MVI, Clean Architecture,
  multi-module setup, or asks "is my architecture good?", "how should I
  structure this feature?", "am I over-engineering?", or shares a diagram or
  module dependency graph. Also trigger when reviewing new feature PRs that
  touch multiple layers (data / domain / presentation) or when a user is
  starting a new Android project and wants guidance on structure.
---

# Architecture Reviewer — Android

## Evaluation Framework

### 1. Layer Separation Audit
Check adherence to the chosen architecture pattern:

| Pattern | Expected layers | Common violations to flag |
|---|---|---|
| Clean Architecture | Presentation → Domain → Data | Domain importing Android SDK; Repository in presentation |
| MVVM | View ← ViewModel → Repository | Business logic leaking into View; LiveData in Repository |
| MVI | View → Intent → Reducer → State | Side-effects in reducer; mutable State exposed to View |
| Multi-module | `:app` → feature modules → `:core` | Circular deps; feature modules importing each other directly |

### 2. Dependency Direction Check
- Dependencies must flow inward (toward domain/core).
- Flag any upward or lateral dependencies.
- Check `build.gradle` / `build.gradle.kts` `implementation` vs `api` leakage.

### 3. Android-Specific Concerns
- **God Activities/Fragments** — logic that belongs in ViewModel or UseCase.
- **Context leaks** — non-Application Context stored in long-lived objects.
- **Hilt/Dagger module sprawl** — unnecessary `@Module` proliferation.
- **Navigation graph sprawl** — deeply nested nav graphs without clear ownership.
- **WorkManager vs Coroutine misuse** — long work in coroutines without
  WorkManager persistence guarantees.

### 4. Scalability Signals
- Feature modules that are too large (> ~15 screens) → suggest splitting.
- Shared `:core` module becoming a dumping ground → suggest `:core-ui`,
  `:core-network`, `:core-data` split.

## Output Format
1. **Score** (1–10) with one-line justification per dimension:
   - Layer Separation, Dependency Direction, Testability, Scalability
2. **Top 3 issues** — concrete, with file/module references where available.
3. **Recommended refactors** — prioritised by impact vs effort.
4. **Architecture diagram** (ASCII or Mermaid) showing ideal target state.
