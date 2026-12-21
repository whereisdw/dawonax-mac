# DawonAX for macOS

**Run unattended Mac automation with a local action ledger, explicit permission boundaries, instant emergency stop, and passkey phone approval.**

DawonAX is a native macOS 14+ app for developers who run long-running or overnight workflows on their Mac and want clear visibility and control while away from the keyboard.

## What DawonAX Does

- **On-Device Action Ledger** — Records verified actions your Mac completes locally, with estimated time saved and a transparent calculation basis sheet.
- **Per-Domain Permission Scopes** — Choose clear permission tiers for each workflow domain so nothing runs outside the boundaries you set.
- **Asymmetric Remote Safety Control** — Trigger an emergency stop immediately; resuming requires explicit step-up confirmation.
- **Phone Biometric Approval (WebAuthn / Passkey)** — Pair your phone via QR code using a lightweight web app (no separate mobile app install required) to review status and approve guarded actions with Face ID or Touch ID.
- **On-Device AI Toggle** — Enable or disable on-device AI assistance anytime, with deterministic rule-based fallback.
- **Local-First & Privacy-Preserving** — Your action history and approval rules stay on your Mac.

## Download & Install (v1.0.2 — Apple Notarized)

1. Download **`DawonAX-1.0.2-macOS.dmg`** and **`DawonAX-1.0.2-macOS.dmg.sha256`** from [DawonAX v1.0.2 Release](https://github.com/whereisdw/dawonax-mac/releases/tag/v1.0.2).
2. Verify the SHA-256 checksum (recommended):
   ```bash
   shasum -a 256 -c DawonAX-1.0.2-macOS.dmg.sha256
   ```
3. Open `DawonAX-1.0.2-macOS.dmg` and drag **`DawonAX.app`** into **`Applications`**.
4. Launch **DawonAX** — the DMG is signed with Developer ID and **Apple Notarized** (Gatekeeper verified).

## Requirements

- Mac with Apple Silicon (`arm64`)
- macOS 14.0 (Sonoma) or later

## Verification

You can verify the notarized app signature locally after installation:

```bash
spctl --assess --type execute --verbose /Applications/DawonAX.app
```
