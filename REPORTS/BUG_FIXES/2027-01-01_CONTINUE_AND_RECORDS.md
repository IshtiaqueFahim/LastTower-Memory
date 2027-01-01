# Bug fixes: continue, personal best, pause exit

| | |
|---|---|
| Date | 2027-01-01 |
| Task ID | None assigned |
| Agent | Claude Code (Opus 5.6) |
| Game repository | `IshtiaqueFahim/LastTower` (private) |
| Game branch | `task/continue-records-fixes` |
| **Game commit with the fixes** | `88d4c142e1f97da7a23a04a4948889da81a0b08b` |
| Base | `f4fa3a6` on `feature/city-balancing` (see "Branch base") |
| Memory branch | `report/continue-records-fixes` (commit SHA in the task reply; a file cannot contain its own) |
| PR / merge | **Merged into `develop`** on 2027-01-01 with the user's approval, merge commit `30a1cd85a88f4be62f4043886fab4358a72fa581`. No PR; `main` unchanged |
| Approval | The user approved the full recommended set before implementation |

## Objective

The user reported two bugs: a Classic continue (rewarded ad) resumed from a hopeless position, and a
continued run never counted for the personal best. They also asked for a check for other confusing logic.

## Branch base

The protocol asks for task branches from the latest `develop` (`de0d1ec`). `develop` does not contain the
v1.0.1 release commit (`13acd73`) and three other commits that are on `feature/city-balancing`, so the task
branch starts at the head of that branch. The merge into `develop` also brought those four commits. It had no
conflicts, and the merged files are identical to the tested task branch.

## Bugs, causes and fixes

Paths are in the game repository.

### 1. Classic continue resumed on an unplayable sliver (reported)

- **Root cause:** `ClassicMode.revive()` cleared the missed block and spawned the next one from the
  unchanged top slab. A run normally ends because that slab is already tiny.
- **Evidence:** 3,000 seeded simulated runs per player profile on the real rules. Modelled players, not
  measured people. "After" widens both axes to at least 50 %.

| Profile | Median narrow side at death | Median extra blocks before | After |
|---|---|---|---|
| Beginner | 4 % | 1 | 15 |
| Casual | 3 % | 2 | 21 |
| Intermediate | 3 % | 2 | 29 |
| Advanced | 2 % | 2 | 44 |

- **Fix:** the top slab is widened about its centre to at least 50 % of the start span on each axis, and
  never shrunk. The width is stored in the run journal, so a restored run rebuilds the same slab. Journals
  from older builds still restore, with the slab unchanged.
- **Files:** `game/core/game_rules.gd`, `game/core/classic_rules.gd`, `game/modes/classic_mode.gd`,
  `game/progression/run_checkpoint.gd`

### 2. A continued run never counted for the personal best (reported)

- **Root cause:** one `revived` flag marked the whole run as not competitive, including the part played
  before the ad. With a best of 50, reaching 60, continuing and ending at 65 saved nothing; declining the ad
  would have saved 60. Record Gems, height milestones, height achievements, the leaderboard score and
  single-run challenges were lost too. This was a deliberate old rule, not a coding slip.
- **Fix:** a snapshot is taken when the continue is used (`GameMode.before_continue`), and
  `RunResult.clean()` returns the unassisted part.

| Counts the whole run | Counts only the part before the ad |
|---|---|
| Personal best, record Gems | Leaderboards |
| Gameplay Gems, XP, lifetime counters | Height milestones |
| Longest perfect streak | Height achievements, including the Nebula unlock |
| Cumulative challenges, City building | Record achievements, single-run challenges |

- **Abuse guard:** `save.cfg` stores `best_clean` beside `best`, so rebuilding a lost profile from it cannot
  unlock Nebula from a continued best.
- **Files:** `game/main.gd`, `game/modes/game_mode.gd`, `game/modes/swing_mode.gd`,
  `game/progression/run_result.gd`, `game/progression/progression.gd`, `game/progression/challenges.gd`,
  `game/progression/play_games_sync.gd`, `game/progression/profile_store.gd`, `game/systems/settings.gd`,
  `game/ui/progression_ui.gd`

### 3. "New personal best" banner during a continued run was false

- **Root cause:** the in-run banner ignored the `revived` flag, while saving respected it.
- **Fix:** resolved by fix 2; the best it announces is now saved.

### 4. Home or Restart from Pause discarded the run

- **Root cause:** both exits cleared the run checkpoint without settling the run. Record, Gems and XP were
  lost without a warning, whereas force-closing the app kept the run.
- **Fix:** both exits settle the run once (`_save_left_run()`) and show a notice with the Gems. No ad is
  shown, and the run does not count toward the next interstitial. A run with no placement is not recorded.
- **Files:** `game/main.gd`, `game/progression/progress.gd`

### 5. Continue was offered on towers of 0 to 9 blocks

- **Root cause:** the offer checked only ad availability.
- **Fix:** offered from 10 blocks or storeys (`ads.revive_min_height`), in both modes.
- **Files:** `game/progression/economy.json`, `game/progression/progression.gd`,
  `game/progression/progress.gd`, `game/main.gd`

### 6. App killed during the continue ad lost the continue

- **Root cause:** a restored run that had already ended was always settled at once.
- **Fix:** an unused continue is offered again at launch. The button shows "Loading ad…" for up to 12 s; with
  no ad by then, or on "No thanks", the run is settled once. The player has to watch an ad again.
- **Files:** `game/main.gd`, `game/ui/game_ui.gd`, `game/ui/progression_ui.gd`

### 7. Very short runs brought the next interstitial closer

- **Root cause:** every settled run increased the ad pacing counter, even runs under 5 placements that earn
  no Gems.
- **Fix:** only runs that qualify for Gems count. This can only reduce interstitials; no frequency or
  cooldown value was changed.
- **File:** `game/progression/progress.gd`

### 8. The first run always showed "NEW RECORD"

- **Root cause:** any score beat a stored best of 0. It also paid 10 record Gems and unlocked "Beat a
  personal best".
- **Fix:** the first run of a mode sets the best without the badge, those Gems or that achievement.
- **File:** `game/main.gd`

### Other files changed

- Tests: `game/tests/test_continue.gd` (new, with its `.uid`), `game/tests/test_progression.gd`,
  `game/tests/test_release_services.gd`, `game/tests/test_store_ads_reliability.gd`
- Docs: `docs/CONTINUE_AND_RECORDS_RESULTS.md` (new), `docs/PROGRESSION_ECONOMY_SPEC.md`, `CLAUDE.md`

Three existing test files were edited. Two of them match source text that changed. In `test_progression.gd`
the revived-run case now passes `is_record = false`, because its old input asserted the rule this task
replaced. Reviewers should check that these edits do not weaken coverage.

## Tests

All automated, on a MacBook with headless Godot 4.7.2.

| Suite | Checks | Failed |
|---|---|---|
| `test_continue` (new) | 38 | 0 |
| `--cp_test` (real modes in the running game; 13 checks are new) | 40 | 0 |
| `run_tests` | 12,852 | 0 |
| `test_progression` | 379 | 0 |
| `test_phase8` | 259 | 0 |
| `test_city` | 252 | 0 |
| `test_store_ads_reliability` | 190 | 0 |
| `test_challenges` | 175 | 0 |
| `test_release_services` | 160 | 0 |
| `test_graphics_compat` | 160 | 0 |
| `test_cloud_save` | 145 | 0 |
| `test_monetization` | 98 | 0 |
| `test_final_hardening` | 84 | 0 |
| `test_skyline_geometry` | 44 | 0 |
| `test_overnight` | 37 | 0 |
| `test_run_checkpoint` | 37 | 0 |
| Prototype `test_movement_xz` / `test_stack_logic` | 31 / 30 | 0 / 0 |

- Release configuration audit: 0 blockers, 8 issues (warnings and notes). One warning: Play Games has no app
  ID, so leaderboards and cloud save are off in this configuration.
- The continue card was checked in desktop captures at 540 x 1200 and 900 x 1440. No clipping.
- Three checks in `test_continue` only match source text. They do not exercise the behaviour.
- During development the new test file first failed to load because of a wrong helper name. Fixed; no game
  code was involved.

### Not tested

- No Android build and no physical device run.
- No real AdMob ad; the re-offer used a mock and a no-fill stand-in.
- No tap-through of Pause > Home / Restart. The self-test calls the save function behind those buttons
  directly, so the notice and the transition have not been seen on screen.
- The widening animation, the "Loading ad…" state and the game-over line for continued runs were not
  checked visually.
- `test_atmos_exact` (needs a GPU) was not run; no rendering code changed.

## Not fixed, or needs investigation

1. **Interstitial settings differ from the approved decisions.** `DECISIONS/MONETIZATION.md` and the shipped
   `economy.json` disagree. Changed in the v1.0.1 commit `13acd73`; not touched here.

| Rule | Approved in memory | In the game |
|---|---|---|
| Cooldown between interstitials | 180 s | 45 s |
| Cooldown after a rewarded ad | 180 s | 45 s |
| Rolling cap | 4 per 30 min | 6 per 20 min |
| Session start grace | 120 s | 30 s |
| Shortest run that allows one | 20 s | 8 s |
| None after a record or level-up | Yes | Off |

2. **Existing bundle.** The v1.0.1 (17) bundle predates these fixes. Shipping them needs a new build and
   version code, which needs user approval.
3. **Past runs are not repaired.** Bests already lost to the old rule cannot be recovered.
4. **Perfect-streak achievements still count streaks made after a continue.** This is the old behaviour; the
   streak restarts at the continue.
5. **Skyline continue is unchanged.** It returns one life on the building as it stands. Whether a badly
   leaning building leaves a fair chance was not measured.
6. **A failed continue ad still ends the run,** with no second try.
7. **50 % width and the 10-block minimum are model-based.** They need real play to confirm.

## Decisions needed from the user

- Whether to prepare a new release build, after a device check.

Decided on 2027-01-01: the task branch was merged into `develop`, and the user asked for no change to the ad
logic, so the shipped interstitial values stay. `DECISIONS/MONETIZATION.md` still lists the older values.

## Suggested review focus

- `game/main.gd`: `_settle()`, `_save_left_run()`, `_offer_restored_continue()`, and whether any path can settle twice.
- `RunResult.clean()` and its uses in `progression.gd`, `challenges.gd` and `play_games_sync.gd`.
- `ClassicMode.revive_with()` together with `replay()`.

The game repository is private, so a reviewer needs access to it to inspect the diff.
