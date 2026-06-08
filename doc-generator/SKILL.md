---
name: doc-generator
description: >
  Generates documentation for Android Kotlin/Java code: KDoc comments,
  README files, architecture decision records (ADRs), API surface docs,
  module READMEs, and onboarding guides. Trigger this skill whenever the user
  asks to "document this", "write KDoc", "generate a README", "create an ADR",
  "add comments", or "explain this module to a new developer". Also trigger
  proactively when the user shares undocumented public APIs, complex
  algorithms, or module-level code that clearly lacks documentation. Use this
  skill for any documentation deliverable related to an Android project,
  even if the user only says "can you document this class?" or "write docs".
---

# Doc Generator — Android / Kotlin

## Documentation Types

### KDoc (Kotlin) / Javadoc (Java)
Generate idiomatic KDoc for:
- **Classes / Interfaces / Objects**: purpose, usage example, thread-safety note
- **Functions**: `@param`, `@return`, `@throws`, `@sample` where applicable
- **Properties**: one-line description; note if observable (StateFlow, LiveData)
- **Extension functions**: clarify receiver semantics

KDoc template:
```kotlin
/**
 * [Short one-line summary ending with a period.]
 *
 * [Optional longer description. Explain *why*, not just *what*.]
 *
 * @param paramName Description of the parameter.
 * @return Description of return value. Omit for Unit.
 * @throws ExceptionType When this exception is thrown.
 *
 * Example:
 * ```kotlin
 * val result = myFunction(param)
 * ```
 */
```

### Module README
Each Gradle module should have a `README.md` covering:
1. **Purpose** — what this module owns
2. **Public API** — exported classes / interfaces
3. **Dependencies** — other modules and external libraries
4. **Setup** — any required configuration or secrets
5. **Testing** — how to run this module's tests in isolation

### Architecture Decision Records (ADRs)
Use the MADR format:
```markdown
# ADR-NNNN: [Title]
Date: YYYY-MM-DD
Status: Proposed | Accepted | Deprecated | Superseded by ADR-XXXX

## Context
[What is the issue we're seeing that motivates this decision?]

## Decision
[What is the change we're proposing?]

## Consequences
[What becomes easier or harder because of this change?]
```

### Onboarding Guide
- Prerequisites (Android Studio version, JDK, emulator setup)
- Clone + first build steps
- Environment variables / `local.properties` keys needed
- How to run tests
- Key architectural concepts a new developer must know

## Quality Rules
- Never state the obvious (`// increments i by 1` → useless).
- Explain *intent* and *invariants*, not mechanics.
- Keep KDoc in sync with function signature — flag any mismatch found.
- Use plain language; avoid jargon without definition.
