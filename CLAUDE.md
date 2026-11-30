# Radiant Fusion — project notes

A neon match-3 browser game where you **slide whole rows/columns** (wrap-around) to match 3+ tiles.
Single file: `index.html` (vanilla JS + Canvas 2D, Web Audio synth, no build step).
Played via **GitHub Pages from `main`** on iPad and phone (portrait + landscape).
`preview.html` is an old tile-design preview page (not part of the game).

## Working agreements
- The owner communicates in **Dutch**; in-game text is **English**.
- Commit and push **directly to `main`** (also keep the working branch in sync). Small, descriptive commits.
- Test with headless Playwright (Chromium is preinstalled) on desktop 1280×960 **and** `devices['iPhone 13']`.
  Open `index.html#debug` to get `window.__rf` (game state `GS` + helpers) and `window.__rfLayout()`.
  Set `localStorage rf_help_seen=1, rf_tut=1` to skip intro/tutorial.
- Before committing, syntax-check the script: extract `<script>` content and run `node --check`.
- Give honest, critical feedback; ask a short question when a design choice is genuinely the owner's.

## Core design (decisions made with the owner — keep these)
**Board & layout**
- Landscape: 10×8 board, HUD beside it. Portrait: 8×10 board, HUD above/below. Board transposes on rotation.
- Canvas matches the screen aspect ratio (no letterboxing).

**Elements (7, glossy icons that show what they do)**: Bolt (energy), Flame (explode), Ice Cube (freeze hazards),
Wave (wash lines), Coin (coins), Vortex (pull in), Radioactive (from L3: radiation / mutation / NUKE).
- Match **3 = coins**, **4 = small effect**, **5 = big effect**, **6+ or L/T = huge effect** (with background spectacle:
  tsunami wave, wall of fire, frozen screen, lightning, spiralling universe, mushroom cloud, coin rain).
- Per-tile payout multiplier for size: 4 ×1.8, 5 ×3, 6+ ×5. Big combos must feel worth the energy.
- **No gold tiles** (owner disliked them) — effects create Coin tiles instead.
- **Fusions (option A):** two 4+ matches of *different* elements in one move fuse (22 fusions, codex in Help).
- **Codex (secret, persists across runs in localStorage):** undiscovered fusions show only a cryptic hint (no ingredients).
  **Mastery** per fusion by use count: I → II at 3 uses → III at 7 (`MASTERY_AT`). II = bigger numbers, coins ×3;
  III = **GIGA**: mirrored second explosion, coins ×4, full-screen spectacle.
  **3 secret patterns**: Jackpot Cross (plus of Coins), Triple Rail (one slide → 3+ separate matches), Prism (all 6 basic
  elements in one move, once per level). **Milestones** at 5/10/15/20/25 discoveries: a Relic + permanent +5% coins each.

**Energy**: 1 tile slide = 1 ⚡, longer slides cost progressively more (drag limit and price use the same integer formula).
The dilemma "do I have enough energy for the big combo?" is intentional.

**Drag preview**: while dragging, matching tiles light up and a label shows cost → effect/fusion → coins
(exact for plain matches, marked `+` because cascades may add more; `~` when not predictable).

**Levels**: each level has its own goal (`levelGoal(l)`); overflow does **not** carry over (never skip levels).
Level Complete screen = breather: stats, **Reactor Shop**, intro of the next level (goal, reward, hazards, unlocks).
Fresh board and full energy every level. Reward multiplier +0.3× per level.

**Coins**: `GS.wallet` (spendable) is separate from `GS.score` (progress/highscore). Spending never costs progress.
**Shop**: real dilemma — prices are a fraction of the level goal; items tagged PERMANENT (price escalates per purchase:
Battery, Coin Magnet, Relic Crate) or NEXT LEVEL ONLY (Power Surge, Ignition Spark, Hazard Shield, Spare Reshuffle, Instant Save).

**Relics**: no free relics per level. Only via the shop's Relic Crate or **hidden secret numbers**:
magic numbers (repdigits / ascending / descending like 12,345, 22,222, 654,321) lie on the score path but are
**never shown** in the HUD. A move that ends within ±`LUCKY_MARGIN` (1.5% of the level goal, min 100) of the active
secret number reveals a relic (popup tells which number it was). Overshoot → silently pick the next one.

**Overdrive Rush**: charge 8 points with big matches **from your own move only** (4=1, 5=2, 6+=3; cascades don't count).
Full → pulsing **IGNITE** button, the player chooses the moment. Rush: starts at 8 s, clock runs full speed on the player's turn
and at `OD_ANIM_RATE` (40%) during animations/cascades (paused only for popups) — owner wants it to feel like a rush;
the Overdrive meter shows empty and does **not** charge during the rush,
moves are free, board turns into 5 elements (`OD_ELEM_COUNT`), every matching move +1.5 s and multiplier ×2→×3→×4→×6→×8→×10,
**the rush multiplier, time bonus and jackpot base only count the player's own match — cascades pay normally** (owner found it OP),
a move without a match resets to ×2 and −2 s, max 12 s. Ends in a **jackpot roll** (odds improve with peak multiplier).
Effects keep their normal tier during the rush (no effect chaos).

**Save Core** (from L2): floats over a fixed column, drops one row per move, tiles slide behind it, can only be hit by
an *effect*. Hit = progress saved; continue from the title / game-over screen as often as you like.

**Hazards** (high risk, high reward; max **2 types per level**, cap of 2–4 on the board, introduced in the level intro):
Reactor Core (L4, countdown), Virus (L5, crawls and leaves Husks — deliberately gross), Black Hole (L6, grows, harvest × mass),
Fog (L7), Energy Leech (L8), Lava Crack (L9), Boss every 5 levels from L10 (only effects hurt it), Glitch (L12).
Danger Zone: 3+ hazards on the board = coins ×1.5.

**Sound**: no background music (owner found it irritating). Sound only for animations/effects and for countdowns
about to run out (last 3 s of Rush / Last Chance, Reactor Core at 1). No UI clicks on slide/snap; coin tinkle is soft. 🔊/🔇 toggle next to HELP (localStorage `rf_sound`).

**HUD**: the VAULT (this move's pot) sits directly next to the 🪙 total (left of it; portrait: top-left).

**Visual rules from the owner**: screen flashes only for rare moments; no colour overlay for combos — the background
gets more spectacular instead (warp stars, shockwaves, aurora); effects may be exaggerated; messages/toasts stay long enough.

## Open items (owner is play-testing)
- Shop prices: "fine for now", owner will test longer.
- Overdrive Rush tuning: start time (8 s), +1.5 s per match, 12 s max, animation clock rate (40%), multiplier ladder, how harsh a miss feels.
- Level goal curve (`levelGoal`) and hazard frequency are first estimates.
- Hidden relic margin (`LUCKY_MARGIN` 1.5%) is a first estimate — tune by how often relics show up.
- Rush with 5 elements: check if it still feels like "continuous matches".
- Codex tuning: mastery thresholds (3/7), pattern strength/frequency (Prism and Triple Rail frequency untested in real play),
  permanent +5%/milestone coin bonus.
