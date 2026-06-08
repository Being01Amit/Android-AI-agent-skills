---
name: claudes-reasoning
description: >
  Exposes and narrates Claude's step-by-step reasoning process for complex
  Android problems before committing to an answer. Trigger this skill when the
  user asks a hard debugging question, a trade-off question ("should I use X or
  Y?"), a performance-sensitive design question, or explicitly says "think
  through this", "walk me through your reasoning", "why did you choose that",
  or "explain your thought process". Also trigger for tricky Kotlin coroutine
  lifecycle bugs, complex Jetpack Compose recomposition issues, and any
  situation where the wrong answer could cause data loss or a production crash.
  When in doubt, use this skill — visible reasoning builds trust.
---

# Claude's Reasoning — Android Context

## When to Use Extended Reasoning
- Coroutine scope / lifecycle mismatch bugs
- Compose recomposition and state stability analysis
- ProGuard / R8 rule reasoning
- Threading model decisions (Main / IO / Default dispatcher)
- Memory leak root-cause analysis (LeakCanary traces)
- Version compatibility trade-offs (minSdk vs API usage)
- Security decisions (Keystore, BiometricPrompt, network security config)

## Reasoning Protocol

### Step 1 — Restate the Problem
Paraphrase the user's question to confirm understanding. Surface any hidden
assumptions.

### Step 2 — Gather Context
List what information is known vs unknown. Ask for:
- Relevant code snippets (ViewModel, Repository, Composable)
- Android / Gradle / Kotlin version
- Crash logs or stack traces if applicable

### Step 3 — Enumerate Hypotheses
List candidate root causes or design options, ranked by likelihood.

### Step 4 — Reason Through Each
For each hypothesis/option:
- Evidence FOR
- Evidence AGAINST
- Android SDK / Kotlin behaviour that confirms or denies

### Step 5 — Synthesise & Recommend
State the conclusion with confidence level (High / Medium / Low) and explain
the deciding factor.

### Step 6 — Verify
Suggest a concrete way to verify: a unit test, a log statement, a
Profiler/LeakCanary check, or an emulator reproduction step.

## Output Format
Use clearly labelled sections matching the 6 steps above. Keep Step 3–4
collapsible (use `> details` blocks if the IDE supports markdown folding).
End with a **TL;DR** of ≤ 3 sentences.
