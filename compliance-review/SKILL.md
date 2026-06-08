---
name: compliance-review
description: >
  Reviews Android apps and code for compliance with Google Play Store policies,
  Android platform requirements, privacy regulations (GDPR, CCPA, COPPA), and
  accessibility standards (WCAG / Android Accessibility). Trigger this skill
  when the user mentions "Play Store submission", "policy violation", "privacy
  policy", "data safety section", "permissions audit", "accessibility audit",
  "GDPR compliance", "COPPA", or asks "will this get rejected?", "what
  permissions do I need?", "is this allowed on Play Store?". Also trigger
  proactively when reviewing code that touches location, camera, microphone,
  contacts, advertising IDs, in-app purchases, or user-generated content.
---

# Compliance Review — Android / Google Play

## Compliance Domains

### 1. Google Play Store Policies
- **Permissions**: Declare only permissions required for current functionality.
  Flag `READ_CONTACTS`, `ACCESS_FINE_LOCATION`, `RECORD_AUDIO`,
  `READ_CALL_LOG` — these require justification in the Data Safety form.
- **Deceptive behaviour**: No hidden functionality, no icon/name misleading
  users about app purpose.
- **Monetisation**: IAP must use Google Play Billing; no side-loading of
  alternative payment flows.
- **Ads**: Ad SDKs must comply with Play's Families Policy if app targets
  children; no full-screen interstitials during gameplay.

### 2. Privacy & Data Regulations
| Regulation | Key checks |
|---|---|
| GDPR | Consent before data collection; right-to-erasure mechanism; data processing disclosure |
| CCPA | "Do Not Sell" opt-out; privacy policy link in settings |
| COPPA | Age gate if targeting under-13; no behavioural ad targeting for children |

### 3. Android Data Safety Form
Map each SDK and data collection point to the Play Console Data Safety
categories:
- Data collected (type, whether shared, whether required)
- Security practices (data encrypted in transit / at rest)

### 4. Accessibility (Android Accessibility / WCAG 2.1 AA)
- All interactive elements have `contentDescription`
- Touch targets ≥ 48dp × 48dp
- Text contrast ratio ≥ 4.5:1 (normal text), ≥ 3:1 (large text)
- No information conveyed by colour alone
- TalkBack navigation order is logical

### 5. Target API Level Requirements
- Current Play requirement: `targetSdkVersion` ≥ 34 (as of 2025)
- `compileSdkVersion` must match or exceed `targetSdkVersion`

## Output Format
1. **Compliance Summary Table** — domain → status (✅ Pass / ⚠️ Warning / ❌ Fail)
2. **Findings** — one section per failed/warned domain with remediation steps
3. **Data Safety Mapping** — table of data types collected and their attributes
4. **Submission Readiness** — go / no-go with blocking vs non-blocking issues
