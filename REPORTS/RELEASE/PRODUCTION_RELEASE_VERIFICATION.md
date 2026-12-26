# Production Release Verification

**Status: Pending — this file is a tracking placeholder, not evidence that checks passed.**

Detailed source report required in game repository:
`docs/release/PRODUCTION_RELEASE_VERIFICATION.md`

The release agent must record:
- Chronological actions, commands, and purpose.
- Files inspected/modified.
- Tools installed and configuration changes.
- AAB validation output and bundletool version.
- Package ID, version name, and version code.
- Signing certificate fingerprint comparison against active Play Console upload key.
- Errors/warnings and their classification.
- Actual blockers and smallest next user action.
- Confirmation that no upload, rollout, signing-key change, or unnecessary AAB regeneration occurred.

Never include passwords, private keys, keystore contents, or secret tokens.
