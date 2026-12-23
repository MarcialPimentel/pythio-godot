# Pythio — notes for Claude

## The game and its design: read `docs/game-design.md` first
Pythio is real-time, high-APM "plate spinning" healing in the style of WoW raid frames,
combined with roguelite build-crafting through tag-based spell synergies. Endless rounds;
any death ends the run.

- **`docs/game-design.md` is the single source of truth for what the game is.** Read it
  before making any design decision, and check every change against its **pillars**
  (triage pressure, meaningful choices, escalating chaos, readable feedback). It wins over
  every other design doc. Items marked **[Decided]** are the owner's; **[Proposed]** are
  Claude's suggestions awaiting his call. When you change how the game works, update the
  matching section (and its tunables table) in the same PR and add a changelog line.
- **`docs/roadmap.md` is the work plan:** what to build next, one bullet ≈ one PR ≈ one
  GitHub issue. Favour work that makes combos and synergies matter.
- `docs/spells.md` is the spell catalog with real numbers. `docs/design-direction.md` is
  the frozen record of the 2026-10-21 design review (the *why*). `docs/design.md` is the
  original web game's doc: ideas only.
  `docs/art-assets.md` lists every image, its file name and when it appears; `docs/art.md`
  has the style guide and prompt pack; `docs/art-direction.md` is the Steam art direction
  proposal (steps 1–2 built). `docs/sound-design.md` lists every sound the same way.
  `docs/README.md` indexes every doc; `CHANGELOG.md` lists what changed in each build.
- Private hosting details (server folders, file names, accounts) live only in the git-ignored
  `CLAUDE.local.md`, never in tracked docs.
- Act as a game design veteran: push back when something weakens a pillar and suggest a
  better option. The owner makes the final call.

## Tech
- Godot **4.3**, GDScript, GL Compatibility renderer.
- Main scene: `scenes/Game.tscn` (script `scenes/game.gd`).
- Global systems are autoloads (see `project.godot`): GameManager, SpellSystem,
  DraftSystem, BandageSystem, RunStats, BossDirector, EffectSystem, TargetSystem,
  ContractGenerator, DifficultySystem, EventBus, CleanseSystem, DebuffSystem,
  SoundSystem (plays `assets/audio/sfx/<name>.ogg` by file name; list in `docs/sound-design.md`).
- Data lives in Resources: spells in `resources/spells/*.tres`, schools in
  `resources/specs/*.tres`, contracts and units in `data/`.

**How spells work (the building blocks):**
- A spell (`SpellData`) = cost + cast time + cooldown + **tags** + a list of **effects**
  (`resources/spells/effects/`: heal, heal-over-time, shield, delayed heal, protection,
  death save, extend HoTs, echo mark, consume shields, mana, cleanse). Card text is generated from
  the effects, so it always matches the numbers.
- What an effect leaves on a fighter is a **status** (`components/statuses/`), held by
  `HealthComponent`, which reports ticks and endings to `EffectSystem`.
- `EffectSystem` is the one place healing happens; it runs every passive's hooks
  (`resources/spells/passives/PassiveRule.gd`) and announces events on `EventBus`
  (healed, hot_ticked, shield_absorbed, shield_ended, combo_fired …).
- Add a spell = a new `.tres` in `resources/spells/` built from existing effects; a new
  passive = a `.tres` whose `passive` is a `TagTriggerRule` (when event + tags → do action
  to who; see `docs/game-design.md` section 6). A new *kind* of effect or trigger event is
  code. Ranks share `rank_family`.
- `GameManager` runs a round: `start_round(contract)`, the clock and mana regen in `_process`,
  and ends the run when a fighter dies. A new run emits `EventBus.run_started`; every system
  that keeps per-run state resets on it. `scenes/game.gd` only shows things.
- `DraftSystem` owns the school pick, the pick schedule, offers (school and tag weighting),
  the caps (4 spells + 3 passives), rank-ups, swaps and Skip.
- **Battlefield rules** are `PassiveRule`s in `resources/rules/`, active for everyone unless a
  passive you own lists their `rule_id` in `negates`. `EffectSystem.active_rules()` = rules
  in force + your passives. Effects and passives can answer `would_combo()` (spell glow).
- **Debuffs (Phase F):** `DebuffStatus` (Poison, Bleed, Hex, Dread) put on by `DebuffSystem` from
  round 6; `CleanseSystem` is the F key (charges; the spell on F is `SpellSystem.utility`,
  Cleanse → Purify). Numbers in DifficultySystem.
- `BandageSystem` (Space channel, charges), `RunStats` (effective healing for the summary and
  leaderboard), `BossDirector` (the Crimson Baron's phases; uses `TargetSystem.telegraph()`).

## Folder layout
- `autoload/systems/` — game-wide logic (rounds, spells, targets, difficulty, contracts)
- `autoload/events/EventBus.gd` — shared signals; systems talk through these
- `components/` — reusable node components (HealthComponent) and `statuses/`
- `entities/` — the party member scene (Target)
- `scenes/`, `ui/` — main game scene and panels. `scenes/game.gd` wires the screen together;
  self-contained pieces live in `ui/` (`PickCards`, `HudCounters`, `LeaderboardView`,
  `CardChoicePanel`, `PartyChoicePanel`). Pythio's lines: `data/PythioLines.gd`.
- `data/`, `resources/` — data definitions and .tres files (`resources/spells/effects`,
  `resources/spells/passives`, `resources/specs`)
- `tools/tests/` — automated checks (see its README); `sim_bot.gd` plays real runs for balance

## How to check a change
The project owner is not a programmer and tests by playing. Every change must leave the
game launching and playable. Before opening a PR:
1. `godot --headless --import` then `godot --headless --quit-after 300` from the repo root
   and confirm there are no new `ERROR` / `SCRIPT ERROR` lines. Then `tools/tests/run_all.sh <godot>`
   must pass (CI runs it too; nothing deploys if it fails). Turn what a new test checks into
   `C.ok` / `C.eq` / `C.near` checks (`tools/tests/check.gd`), not just printed lines. A test
   can't name a `class_name` script that uses autoloads (it compiles first): use
   `load("res://ui/PickCards.gd")` instead.
2. In the PR description, write **plain-language test steps** ("Start a run, pick the left
   contract, cast Flash Heal on the first fighter — their health bar should rise").

## How we work (owner ↔ Claude)
- Claude opens one PR per change with plain-language test steps. When the change is a roadmap
  bullet, the PR description says "Closes #N" for that bullet's GitHub issue. Every PR gets a CI check
  (smoke test + web build, downloadable under the PR's Checks → Artifacts).
- When the owner asks for a whole phase at once, it goes in **one branch and one PR for the
  phase**, with one commit per roadmap issue, and the PR closes all of them.
- Merge on Marz's "merge #N", or a Studio Head proxy merge that passes every check in `_runs/README.md` in the GameDev folder; merge only the PR named.
  Merging to `master` deploys to https://marz.gg/games/pythio/ automatically.
- Start a new session by reading `docs/roadmap.md` → "Where we are", then
  `docs/game-design.md`. Keep "Where we are" current at the end of each batch of work.
- Testing without a screen: `godot --headless --script <test>.gd` drives the game; real
  screenshots via `xvfb-run godot --rendering-driver opengl3 --script <shot>.gd`.

## Working rules
- One feature or fix per pull request, on its own branch. Never push to `master` directly.
- Keep file names' capitalization consistent with how they're referenced (the game must
  run on Windows, Mac and Linux).
- Prefer EventBus signals over systems calling each other directly.
- Tunable numbers (damage, mana, rewards) belong in DifficultySystem/ContractGenerator
  exports or .tres data, not hard-coded in logic.
- Don't commit Godot `*.tmp` files or the `.godot/` folder.
- Don't change art direction, add new mechanics, or rename spells without the owner's OK.

## Ship and build notes

_Read by the `ship`, `next-build` and `prod-run` skills, which keep no per-game notes of their own. Keep this section current when the deploy or build process changes._

### Shipping (merge, deploy, live check)

- **Default branch:** `master` (not main). **Merge style:** merge commit (`gh pr merge --merge`), the repo's history is all "Merge pull request #N".
- **Deploy:** `.github/workflows/web.yml` ("Web build & deploy") runs on push to `master`: stamps the build, smoke-tests, exports for the web and uploads to marz.gg over FTP.
- **Live check:** the build stamp is inside the game file:
  `curl -s "https://marz.gg/games/pythio/index.pck?v=$(date +%s)" | grep -aoE 'Build [0-9]+ · [0-9a-f]{7}' | head -1`
  The `?v=` part skips the host's cache (without it you can get an old build; since #100 the page itself loads `index.pck?v=<commit>`).
  It must contain `<sha7>` of the merge commit (and the run number of the deploy run). The browser may cache the old game; tell Marz to hard-refresh (Ctrl+F5) if he sees the old build number in the corner.
- **Playtest link:** https://marz.gg/games/pythio/ (build number in the bottom-right corner).

### Planning and building the next build

- **Where the next build comes from:** `docs/roadmap.md` is the work plan (one bullet ≈ one PR ≈ one issue), grouped into Phase milestones (Phase A, B, …; Backlog is not a phase). The next build is the earliest open Phase (by letter) with open issues Claude can do. Phases stay open with 0 issues until Marz playtests them; roadmap items marked 🟡 or waiting on Marz's art/sound files are his side. Phase H (words, names and flair) is owner-led: Claude exports the words for Marz to edit, then applies his edits. Marz's feedback is recorded as "Owner feedback" bullets in `docs/roadmap.md` (there's no `playtest-feedback` label). PRs have sometimes said "(#N)" instead of "Closes #N", so issues can stay open after shipping. `docs/game-design.md` is the source of truth: items marked **[Proposed]** are Claude's ideas awaiting Marz's call, so they are decisions to ask about. Check every change against its pillars (triage pressure, meaningful choices, escalating chaos, readable feedback).
- **Branch / PR:** one feature per PR on `claude/<slug>`. When Marz asks for a whole phase, one branch `claude/phase-<letter>-<slug>` and one PR, one commit per roadmap issue, closing all of them. PR title like "Phase F: debuffs from round 6, Cleanse on F (#23, #53)". Merged with a merge commit; the default branch is `master`.
- **Before the PR:** the headless tests in `tools/tests/` (`godot --headless --script tools/tests/<test>.gd`, see `tools/tests/README.md`), adding a test for new behaviour, and for balance changes the `sim_bot.gd` run. Don't commit `.godot/` or `*.tmp`.
- **Docs in the same PR:** update the matching section of `docs/game-design.md` and its tunables table, add a changelog line, and tick the roadmap bullet.
