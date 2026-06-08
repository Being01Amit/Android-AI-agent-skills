---
name: code-reviewer
description: >
  Reviews Android Kotlin (or Java) code for correctness, idiomatic style,
  performance, and security. Trigger this skill whenever the user pastes code
  and asks for feedback, review, or a "second pair of eyes". Also trigger for
  PR review assistance, when the user asks "is this the right way to do X in
  Android?", "can you spot any issues?", or shares a Composable, ViewModel,
  Repository, UseCase, or Gradle script. Trigger proactively when code
  contains coroutine usage, Jetpack Compose state, Hilt injection points,
  Room queries, Retrofit service definitions, or WorkManager workers — these
  are high-risk areas that benefit most from review.
---

# Code Reviewer — Android / Kotlin

## Review Checklist

### Correctness
- [ ] Null-safety: no unchecked `!!` operators without justification
- [ ] Coroutine scope: is the right scope used? (`viewModelScope`, `lifecycleScope`, custom)
- [ ] Lifecycle awareness: no coroutines launched in `onStart`/`onResume` without cancellation
- [ ] StateFlow / SharedFlow: cold vs hot, replay buffer, `SharingStarted` policy
- [ ] Room: `@Transaction` where multiple queries must be atomic
- [ ] Retrofit: suspension functions used correctly; error handling present

### Idiomatic Kotlin / Android
- [ ] Prefer `data class` for DTOs; `sealed class`/`sealed interface` for state
- [ ] Use `by viewModels()` / `by activityViewModels()` delegates correctly
- [ ] Avoid `GlobalScope` — always prefer structured concurrency
- [ ] Replace `AsyncTask` (deprecated) with coroutines
- [ ] Compose: stateless composables preferred; state hoisting applied

### Performance
- [ ] No heavy work on Main dispatcher
- [ ] Lazy loading with `LazyColumn` / `LazyRow` for lists
- [ ] Bitmap handling: `BitmapFactory.Options.inSampleSize`, Coil/Glide usage
- [ ] Avoid allocation inside `onDraw()` or tight loops
- [ ] Compose: `remember`, `derivedStateOf`, `key()` used appropriately

### Security
- [ ] Secrets not hardcoded — use `BuildConfig` fields injected at build time
- [ ] Sensitive data not logged via `Log.d`
- [ ] Network: `cleartext` traffic disabled; certificate pinning where required
- [ ] Storage: sensitive data in `EncryptedSharedPreferences` or Keystore

## Output Format
Group findings into **Critical / Warning / Suggestion** severity tiers.
For each finding:
- Location (class / function / line if available)
- Problem description
- Recommended fix (code snippet preferred)

End with an **Overall Score** (1–10) and a **Summary** of the most important
change to make first.
