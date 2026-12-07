# nubra - KYC

> A polished, clickable React/Vite demo for a fast, reassuring Nubra account-opening journey.

The prototype follows a simple promise: every verification step is clear, recoverable, and resumable. It is intentionally powered by local dummy JSON data—no real KYC, banking, biometric, or identity service is connected.

## Product experience

```mermaid
flowchart LR
  W[Welcome] --> M[Mobile + OTP]
  M --> P[PAN verification]
  P --> A[Aadhaar + OTP]
  A --> B[Bank + IFSC]
  B --> S[Camera selfie]
  S --> G[Drawable signature]
  G --> E[E-sign + OTP]
  E --> R[Review 7/7 verified]
  R --> D[Dashboard]
  M -. retry only .-> M
  P -. retry only .-> P
  A -. retry only .-> A
  B -. retry only .-> B
  S -. retake .-> S
  G -. redraw .-> G
  E -. resend .-> E
```

## Visual direction

- Nubra-inspired navy and electric-blue palette with calm white surfaces.
- Spacious, card-based onboarding with a desktop sidebar and mobile progress bar.
- Clear status language alongside color: `Verified`, `In progress`, `Needs another try`.
- Friendly product copy focused on the next action rather than generic errors.
- Responsive layouts for mobile, tablet, and desktop.
- Camera preview, selfie retake, upload fallback, and drawable signature canvas.
- Info icon on every verification page with copyable dummy values and quick-fill scenarios.

## What is included

### Onboarding screens

1. Welcome / resume application
2. Mobile number and OTP
3. PAN verification with live PAN-card preview
4. Aadhaar consent, OTP send, resend timer, and auto-verification after six digits
5. Bank account, confirmation, IFSC lookup, and simulated penny-drop verification
6. Selfie verification with camera permission, live preview, capture, retake, and upload fallback
7. Drawable signature pad with touch/mouse support and clear action
8. E-sign agreement with Aadhaar OTP and resend timer
9. Final review with masked values
10. Approved, under-review, or rejected dashboard outcome

### Product behavior

- Progress is saved in `localStorage` under `nubra_kyc_v1`.
- Reloading resumes the current step without restoring stale loading states.
- Failed steps preserve previously verified steps.
- OTP resend timers work for mobile, Aadhaar, and e-sign verification.
- “Save & exit” returns to the welcome screen while preserving progress.
- The floating Scenario Control panel switches final outcome states.
- Sensitive-looking values are masked in the review screen.
- Camera streams are stopped after capture, upload, or unmount.

## Run locally

```bash
npm install
npm run dev
```

Then open the Vite URL shown in the terminal, usually `http://localhost:5173`.

For a production build:

```bash
npm run build
npm run preview
```

## Happy-path demo values

| Step | Value |
| --- | --- |
| Mobile | Any valid 10-digit Indian mobile number |
| Mobile OTP | `123456` |
| PAN | `ABCPK1234F` |
| PAN name | `Aarav Mehta` |
| PAN DOB | Any valid date, for example `1999-08-14` |
| Aadhaar | Any 12 digits that do not end in `0000` |
| Aadhaar OTP | `123456` |
| Account number | `50100234567891` |
| Confirm account | `50100234567891` |
| IFSC | `HDFC0001234` |
| Signature | Draw inside the signature pad |
| E-sign OTP | `654321` |

## Failure and scenario testing

Open the blue info icon on each verification page. It provides:

- Individual copy buttons for dummy values.
- One-click “Use this data” for the happy path.
- Quick-fill buttons for the step’s failure scenarios.
- A grey helper note explaining where demo scenarios live.

Magic values are also stored in [`src/data/scenarios.json`](src/data/scenarios.json):

| Scenario | Trigger |
| --- | --- |
| Invalid mobile OTP | `000000` |
| Expired mobile OTP | `111111` |
| PAN mismatch | `ABCPK9999Z` |
| Aadhaar server failure | Aadhaar ending in `0000` |
| Bank verification failure | Account ending in `0000` |
| E-sign timeout | `000000` |

The floating `Scenario control` button lets reviewers choose the final dashboard state:

```text
Approved       → You’re trade-ready 🎉
Under review   → Usually within 1 business day
Rejected       → Corrective action for the affected step
```

## Dummy data files

```text
src/data/
├── dummyUser.json   # happy-path persona and verification values
├── banks.json       # simulated IFSC directory
└── scenarios.json  # failure and timeout triggers
```

## Main source files

```text
src/main.jsx        # React UI, onboarding state, verification flow
src/styles.css      # Nubra-KYC visual system and responsive layout
index.html          # document title and Vite entry point
```


This is a product prototype for demo and evaluation purposes. It does not send real OTPs, access Aadhaar, connect to banks, perform actual PAN checks, upload biometrics, or submit a real account application.
