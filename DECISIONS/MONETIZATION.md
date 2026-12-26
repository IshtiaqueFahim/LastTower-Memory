# Monetization Decisions

_Last consolidated through 2026-12-26._

## In-app purchases
- Remove Ads: **€1.99**.
- Classic skin bundle (PRISM, ART DECO, GLACIER, CARBON ROYAL, PORCELAIN): **€1.99**.
- Individual Skyline Builder skins: **€0.99** each.
- Skyline Builder bundle: **€1.99**.

Do not change prices or bundle contents without explicit user approval.

## Rewarded ads
Each run may offer both opportunities, each at most once per run:
1. Optional revive ad.
2. Optional double-Gems ad.

Both are allowed in the same run.

## Interstitial ads
Keep these protections:
- No interstitial after a record.
- No interstitial after a level-up.
- No interstitial after a run shorter than 20 seconds.
- No interstitial during the first 120 seconds of a session.
- Minimum 180-second interstitial cooldown.
- Maximum four interstitials per rolling 30 minutes.
- 180-second cooldown after a rewarded ad.

Explicitly removed; do not reintroduce:
- `rewarded_skips_next` rule.
- Eight-interstitials-per-day cap.

Do not change frequency/cooldowns without user approval.
