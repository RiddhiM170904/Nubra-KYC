# nubra - KYC

Clickable React/Vite demo for a guided Nubra account-opening flow.

## Run

```bash
npm install
npm run dev
```

## Happy path demo values

- Mobile: any valid 10-digit Indian mobile number
- Mobile OTP: `123456`
- PAN: `ABCPK1234F`
- PAN name: `Aarav Mehta`
- Aadhaar: any 12 digits that do not end in `0000`
- Bank account: `50100234567891`
- IFSC: `HDFC0001234`
- Signature: click the signature pad
- E-sign OTP: `654321`

Failure values are documented in `src/data/scenarios.json`. Progress is persisted in `localStorage` under `nubra_kyc_v1`, and the floating Scenario control lets reviewers choose the final approved, under-review, or rejected dashboard outcome.
