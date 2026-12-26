# Testing Rules

- Test changed behavior, not merely whether the project opens.
- Prefer focused reproducible tests over unnecessary full regression cycles.
- Xiaomi Pad 6 is the primary routine Android test device.
- Vivo X300 Pro is reserved for final polish, not routine cycles.
- For graphics/performance work, report device, preset, resolution, measured frame-rate observations, and before/after comparison where available.
- For purchases/ads, test changed flows and state handling; avoid casual production purchases or live ad traffic.
- For release artifacts, independently verify package ID, version, version code, signing certificate, and bundle validity.
- Distinguish automated, editor, emulator, and physical-device tests.
- Include failures and flaky behavior; do not omit failed tests.
