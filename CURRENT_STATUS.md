# Current Status

_Last consolidated: 2026-12-26; bug-fix section added 2027-01-01. Re-verify time-sensitive facts before acting._

## Project
- Last Tower is a Godot 4 Android stacking game.
- The user reports the tested build works as intended, with ads and previously identified bugs fixed.
- The user reports Google Play production access is ready.
- Existing production AAB path on the developer machine: `export/LastTower-release.aab`.
- Intended package ID: `dev.lasttower.game`.
- Intended version: `1.0.1`; version code: `17`.
- Previously reported AAB size: approximately 78 MB.
- Do not rebuild or regenerate the AAB without a demonstrated need.

## Bug fixes merged into `develop` (2027-01-01)
- Game branch `task/continue-records-fixes`, commit `88d4c142e1f97da7a23a04a4948889da81a0b08b`.
- Merged into `develop` with user approval, merge commit `30a1cd85a88f4be62f4043886fab4358a72fa581`. `main` is unchanged. Independent review is still open.
- Fixes the Classic continue, the personal best after an ad, runs lost when leaving from Pause, and smaller ad and record issues.
- Automated tests pass. Not yet tested on a device or with real ads.
- The existing v1.0.1 (17) AAB does not contain these fixes. A new build needs user approval.
- Shipped interstitial settings differ from `DECISIONS/MONETIZATION.md`. The user asked for no change to the ad logic (2027-01-01).
- Report: `REPORTS/BUG_FIXES/2027-01-01_CONTINUE_AND_RECORDS.md`.

## Upload-key reset
- Original upload keystore: `/Users/fahim/LastTower-keys/lasttower-upload.jks` (preserve).
- Replacement upload keystore: `/Users/fahim/LastTower-keys/lasttower-upload-2026.jks` (preserve).
- Alias: `lasttower-upload`.
- Submitted certificate: `/Users/fahim/LastTower-keys/lasttower-upload-certificate.pem`.
- Google confirmed receipt and stated activation for 2026-12-22 14:42 UTC (16:42 Tallinn time).
- The activation time has passed, but active status in Play Console and the certificate on the existing AAB still require verification. Do not assume either.
- Never request or commit passwords, private keys, or keystore files.

## Previous verification state
- A prior preflight reportedly showed zero blockers.
- `jarsigner -verify` reportedly returned `jar verified.`, alongside generic certificate/archive warnings. Those warnings alone do not prove an Android App Bundle is invalid.
- `bundletool` was missing at the time, so proper bundletool validation had not yet been completed.
- The user delegated bundletool installation and AAB verification to Claude Code.
- Detailed report required in game repo: `docs/release/PRODUCTION_RELEASE_VERIFICATION.md`.

## Release guardrails
- Do not upload to Google Play or start rollout without explicit user approval.
- Do not regenerate the AAB unless validation identifies a real problem and the user approves the necessary action.
- Do not create another signing key or change the app-signing key.
- Distinguish genuine blockers from informational warnings.
- Verify package, version, version code, AAB integrity, and upload-certificate fingerprint before recommending upload.

## Repositories
- Game: `IshtiaqueFahim/LastTower`.
- Memory: `IshtiaqueFahim/LastTower-Memory`.
- Store project decisions and agent reports in this memory repo; implementation remains in the game repo.
