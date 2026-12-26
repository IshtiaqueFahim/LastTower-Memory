# Production Release Record

## Intended release identity (last known)
- Package ID: `dev.lasttower.game`.
- Version: `1.0.1`.
- Version code: `17`.
- Existing AAB path on developer machine: `export/LastTower-release.aab`.
- Reported size: approximately 78 MB.

## Upload-key reset context
- Original upload keystore: `/Users/fahim/LastTower-keys/lasttower-upload.jks`.
- Replacement upload keystore: `/Users/fahim/LastTower-keys/lasttower-upload-2026.jks`.
- Alias: `lasttower-upload`.
- Submitted certificate: `/Users/fahim/LastTower-keys/lasttower-upload-certificate.pem`.
- Google confirmation stated activation at 2026-12-22 14:42 UTC (16:42 Tallinn time). Verify active upload certificate in Play Console.
- Preserve both keystores. Never expose credentials or overwrite/delete either file.

## Pre-upload checks
1. Confirm Play Console recognizes the replacement upload key as active.
2. Verify existing AAB signing fingerprint matches the active upload certificate.
3. Validate AAB using bundletool.
4. Confirm package ID, version name, version code.
5. Separate genuine blockers from informational warnings.
6. Record evidence in `docs/release/PRODUCTION_RELEASE_VERIFICATION.md` in the game repo.

## Approval boundary
No agent may upload a bundle, start a production rollout, or change store/release settings without explicit user approval. Do not regenerate the AAB unless a verified technical issue makes it necessary and the user approves.
