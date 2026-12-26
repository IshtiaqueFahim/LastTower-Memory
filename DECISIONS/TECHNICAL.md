# Technical Decisions

- Engine: Godot 4.
- Platform: Android-first.
- Architecture: offline-first, no custom backend.
- Graphics presets: Low / Medium / High / Ultra.
- Primary routine test device: Xiaomi Pad 6.
- Vivo X300 Pro is for final polish, not routine tests.
- Production Android package/application ID: `dev.lasttower.game`.
- Existing debug package: `dev.lasttower.prototype`; leave unchanged.
- Set production ID only in the Android Release AAB export preset, as approved.
- Package availability was subject to Google Play acceptance at first upload; verify app identity in Play Console.

## Engineering discipline
Inspect existing architecture first. Avoid unrelated refactors. Preserve saved-data compatibility unless migration is designed. Do not lower Ultra quality to solve performance issues without evidence and approval. Record dependencies, versions, commands, tests, and limitations.
