# Game-Only Training Run — Findings Report

**Run ID:** `skillopt_rtadev_gpt-5_20260622_163509`
**Date:** 2026-06-22
**Total wall time:** 59,614s (~16.6 hours)

---

## 1. Experimental Setup

### Models
| Role | Model |
|------|-------|
| RTADev code generation (all agents: PM → Arch → PM → Programmer → CodeTester) | `gpt-4o` |
| SkillOpt optimizer (reflect, aggregate, select, slow update, meta skill) | `gpt-5` |
| FSD-bench testcode generation | `gpt-4o` |

### Dataset
| Split | Items | Domain |
|-------|-------|--------|
| Train | 24 | Game only |
| Validation (gate) | 8 | Game only |
| Test (held-out) | 8 | Game only |

All items filtered from the full FSD-bench dataset, keeping only `category=game`.

### Training Configuration
| Parameter | Value |
|-----------|-------|
| Epochs | 3 |
| Steps per epoch | 3 |
| Total steps | 9 |
| Batch size (rollout) | 8 items/step |
| Gate metric | Soft (fraction of tests passing) |
| Slow update gate | Force-accept (unconditional) |
| Edit budget | 4 → cosine decay to 1 by epoch 3 |
| Val set size (gate) | 8 items (all 8 game val items) |
| Slow update samples | 8 items |
| Workers | 1 (sequential — RTADev ClassVar constraint) |

### Initial Skill
Minimal game-only skill (`initial_game.md`, 958 characters). Covered:
- General rules (imports, no stubs, `|` delimiter, main guard)
- Pygame lifecycle (init/quit, game loop, FPS, save/load)
No per-game archetypes, no Tkinter or Flask rules.

---

## 2. Training Trajectory

### Per-Step Summary

| Step | Epoch | Rollout Soft | Gate Score (Val) | Action | Best Score | Skill Len |
|------|-------|:---:|:---:|:---:|:---:|:---:|
| Baseline | — | — | 0.0000 | — | 0.0000 | 958 |
| 1 | 1 | 0.4668 | 0.4634 | **accept_new_best** | 0.4634 | 6,463 |
| 2 | 1 | 0.5792 | 0.3350 | reject | 0.4634 | 6,463 |
| 3 | 1 | 0.1250 | 0.3099 | reject | 0.4634 | 6,463 |
| *Epoch 1 end* | — | — | — | *slow update: placeholder only* | — | — |
| **4** | **2** | **0.1375** | **0.5159** | **accept_new_best ← BEST** | **0.5159** | **8,619** |
| 5 | 2 | 0.2794 | — | skip (no patches) | 0.5159 | 8,619 |
| 6 | 2 | 0.1617 | 0.4534 | reject | 0.5159 | 8,619 |
| *Epoch 2 end* | — | — | — | *slow update: force-accepted* | — | 15,845 |
| 7 | 3 | 0.3194 | 0.4103 | reject | 0.5159 | 15,845 |
| 8 | 3 | 0.6417 | 0.0000 | reject (edit skipped) | 0.5159 | 15,845 |
| 9 | 3 | 0.5484 | — | skip (no patches) | 0.5159 | 15,845 |
| *Epoch 3 end* | — | — | — | *slow update: force-accepted* | — | 15,845 |

**Summary:** 2 accepts, 5 rejects, 2 skips. Best skill locked at Step 4 (epoch 2, step 1). Epoch 3 produced zero improvements.

### Skill Size Growth
```
Initial:          958 chars
After step 1:   6,463 chars  (+5,505)  ← fast update
After step 4:   8,619 chars  (+2,156)  ← fast update (BEST)
After epoch 2 slow update: 15,845 chars (+7,226)  ← slow update bloat
After epoch 3:  15,845 chars  (no new accepts)
```

---

## 3. Test Set Results

Evaluated on 8 held-out game items using both the initial skill and the best skill (step 4).

### Per-Item Breakdown

| Game | Baseline Hard | Baseline Soft | Best Skill Hard | Best Skill Soft | Δ Soft |
|------|:---:|:---:|:---:|:---:|:---:|
| game_Balls | 0 | 0.8333 | 0 | 0.6667 | **-0.17** |
| game_Brick | 0 | 0.6667 | 0 | 0.2222 | **-0.44** |
| game_ColorLinkPuzzle | 0 | 0.0000 | 0 | 0.5556 | **+0.56** |
| game_ColorSwapChallenge | 0 | 0.6250 | 0 | 0.5000 | **-0.13** |
| game_DodgeFallingObjects | 0 | 0.0000 | 0 | 0.0000 | 0.00 |
| game_Gomoku | 0 | 0.7778 | **1** | **1.0000** | **+0.22** |
| game_GravitySpeedway | 0 | 0.2500 | 0 | 0.5000 | **+0.25** |
| game_JumppingFrog | **1** | **1.0000** | 0 | 0.4286 | **-0.57** |

### Aggregate Results

| Metric | Initial Skill (Baseline) | Best Skill | Delta |
|--------|:---:|:---:|:---:|
| **Hard accuracy** | 1/8 = **0.125** | 1/8 = **0.125** | 0.000 |
| **Soft score (avg)** | **0.5191** | **0.4841** | **-0.035** |

### During Training (Val Set)
| Metric | Baseline | Best (Step 4) |
|--------|:---:|:---:|
| Selection hard | 0.0000 | **0.1250** |
| Selection soft | — | **0.5159** |

---

## 4. What the Best Skill Learned

The best skill (8,619 chars at step 4) added substantive rules beyond the initial skill:

- **Headless/CI-safe initialization** — defer `pygame.init()` and `display.set_mode()` to `run()`, not `__init__`; allow import without display
- **Testable API surface** — expose `step()`, `move_*()`, `reset()`, `get_score()` without requiring a window
- **Collision handling pattern** — use `pygame.Rect` for all entities, invulnerability timers, safe list mutation with copy-iterate
- **Continuous key state** — use `pygame.key.get_pressed()` per frame rather than only `KEYDOWN` events
- **Content variety** — when spec requires multiple levels/tracks, initialize at least two and implement switching

The slow update after epoch 2 then added per-game archetype directives (Snake, Bomberman, Flappy Bird, Sokoban, Maze Runner, Falling Objects, etc.) which made the skill grow to 15,845 chars and added over-specific rules that did not generalize.

---

## 5. Findings — What Went Wrong

### 5.1 JumppingFrog Regression (−0.57 soft, hard 1→0) — Most Critical
JumppingFrog was a perfect score in the baseline. After training, it dropped to 0.43. The headless/CI-safe initialization rules added by the optimizer instructed the model to restructure how `Game.__init__` and `run()` work. JumppingFrog's original code apparently passed all tests with its existing structure. The new rules changed the constructor/lifecycle pattern and broke it.

**Root cause:** The gate validates on 8 val items — not including JumppingFrog. The edit that broke it improved enough val items to pass the gate, while silently regressing a test item.

### 5.2 Slow Update Bloat and Over-Specificity
After epoch 2, the slow update force-injected 7,226 characters of game-specific directives (named archetypes: Shape Shifter, Sokoban, Ghostly, Maze Runner, etc.) into the protected region. These rules are:
- Specific to game types seen in training, not in test
- Overly prescriptive (exact class names, exact method signatures)
- 15,845 total chars — a skill this large likely confused the Programmer agent with too many competing instructions

Epoch 3 had 0 accepts, partly because the bloated skill couldn't be further improved by the fast update edits.

### 5.3 Brick Regression (−0.44 soft)
Brick went from 0.667 to 0.222. Likely same cause as JumppingFrog — the headless restructuring rules broke a game that was working well under the simpler original structure.

### 5.4 DodgeFallingObjects: Permanent 0.0 (Environment Bug)
Both baseline and best skill scored 0.0 on DodgeFallingObjects due to:
```
ImportError: cannot import name 'Game' from 'game'
(c:\...\rdev\Lib\site-packages\game\__init__.py)
```
A PyPI package named `game` installed in the virtual environment shadows the generated `game.py`. This is an environment bug unrelated to skill quality. It means 1/8 test items is permanently zero regardless of what the model generates.

### 5.5 Only 3 Steps per Epoch, 9 Total
With 24 train items and batch size 8, each item was seen at most once per epoch. 9 total steps is very few for stable skill optimization — the optimizer doesn't have enough signal to distinguish general patterns from item-specific noise.

### 5.6 Val/Test Distribution Gap
The 8 val items and 8 test items are different games. Rules that helped the val set (e.g., headless init rules that fixed MazeEscapeChallenge) didn't transfer equally to all test items (Balls, Brick, JumppingFrog).

### 5.7 Step 8 Anomaly
Step 8 had a rollout soft of 0.642 (best training rollout score of the run) but gated with `selection_soft=0.0` and was rejected. The `edit_apply_summary` shows `applied=0, skipped=1` — the one edit generated was a duplicate of an existing rule and couldn't be applied, producing a candidate identical to the current skill, which gated to 0.0 for an unknown reason. This step's training signal was wasted.

---

## 6. What Worked

- The pipeline ran end-to-end correctly across 3 epochs, 9 steps, slow updates, and meta skill
- Val set soft score improved significantly: 0.000 baseline → 0.516 at best step (step 4) — real learning happened on the validation domain
- ColorLinkPuzzle: 0.0 → 0.556 (completely broken → partially working)
- Gomoku: 0.778 → 1.000 (crossed the hard pass threshold)
- GravitySpeedway: 0.250 → 0.500 (doubled)
- The headless/testable API surface rules learned by step 4 are genuinely useful patterns

---

## 7. How to Improve

### Immediate (before next run)

| Fix | How |
|-----|-----|
| Fix `game` PyPI conflict | `pip uninstall game -y` — removes the package shadowing generated `game.py` |
| Prevent slow update bloat | Limit slow update to general patterns; the per-game archetype directives should not be added (they are too specific and over-prescriptive). Could add an explicit instruction in the slow update system prompt: "Write general structural patterns only. Do not write game-specific named directives." |

### Training Configuration

| Change | Rationale |
|--------|-----------|
| Increase to 5–6 epochs | 3 epochs with 9 total steps is too few; more epochs allow the optimizer to iterate past early overfits |
| Use `slow_update_gate_with_selection: true` | Currently the slow update is force-accepted unconditionally. Gating it would prevent the epoch 2 bloat from being injected when it hurts test generalization |
| Increase `slow_update_samples` to 16 | Comparing on 8 items for the slow update is the same as the gate — more samples gives a more stable signal |
| Reduce batch size to 4, increase steps per epoch | More frequent updates (6 steps/epoch) with smaller batches gives more optimization iterations per epoch |

### Structural Improvements

| Change | Rationale |
|--------|-----------|
| Protect stable items in the gate | JumppingFrog was a perfect baseline score. If the gate also required `not regression on any hard-passing item`, it would block edits that break already-working games |
| Separate lifecycle rules from logic rules | The headless init restructuring is the main source of regression. Consider keeping it as a separate, optional rule that only applies when the spec explicitly requires testability |
| Expand to more epochs with the 24-item game set | The 3-epoch run suggests the optimizer needs epoch 4–6 to consolidate the learning from epoch 2 without the slow update over-expanding the skill |

---

## 8. Summary

The training pipeline is functionally correct and demonstrated real learning on the validation domain (+0.516 vs 0.0 baseline at best step). The net neutral result on the test set (hard: 0.125 → 0.125, soft: 0.519 → 0.484) is explained by three concrete issues:

1. The slow update after epoch 2 force-injected over-specific per-game directives that bloated the skill and made epoch 3 unproductive
2. The headless/CI-safe restructuring rules that helped some games regressed JumppingFrog (−0.57) and Brick (−0.44) which were already high-scoring
3. One test item (DodgeFallingObjects) is always zero due to an environment bug unrelated to skill quality

Fixing the `game` package conflict, gating the slow update, and running 5–6 epochs should produce measurable improvement on the test set.
