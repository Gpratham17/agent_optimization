# RTADev + SkillOpt Integration: Work Report

---

## Part 1: RTADev Core Pipeline

### 1.1 Overview

RTADev is a multi-agent code generation system built on top of FSD-bench, a benchmark of 120 software specification tasks across three categories: **game** (Pygame), **GUI** (Tkinter), and **website** (Flask). Given a software specification in natural language, RTADev uses a team of 6 LLM-powered agents to collaboratively generate a working codebase.

All agents use the same underlying LLM (`gpt-4o-mini` via Azure OpenAI in our setup, configured in `RTADev/0_config/config.yaml`).

---

### 1.2 The 6 Agents

| Agent | Role | Output |
|-------|------|--------|
| **Product Manager** (Pole) | Translates the spec into a formal Product Requirements Document (PRD) | PRD listing all functional requirements |
| **Architect** (Arnold) | Designs the system architecture — class diagrams, method signatures, technology stack | Architecture document with class/method definitions |
| **Reviewer** (Rox) | Runs the alignment check (`arthur_talk`) — existing active agents cross-check a new output for consistency | Alignment pass/fail + regeneration trigger |
| **Project Manager** | Decomposes the architecture into a task plan — ordered file list, packages required, implementation sequence | Task plan with file breakdown |
| **Programmer** (Clorinde) | Takes the PRD + architecture + task plan and generates actual Python source code files | All `.py` files (and templates for Flask) |
| **Code Tester** | Smoke-tests the generated code by running `main.py` with a 2-second subprocess timeout | Pass (no crash) or Fail (crash/import error) + one attempt at repair |

---

### 1.3 Detailed Pipeline Flow

```
INPUT: Software specification (.md file from FSD-bench dataset)
│
▼
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 1: Product Manager                                        │
│  Prompt: spec → PRD                                              │
│  Output: Formal requirements document listing all features       │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 2: Architect                                              │
│  Prompt: PRD → Architecture                                      │
│  Output: Class diagrams, method signatures (e.g.                 │
│          move_player(self, direction: str) -> None)              │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  ALIGNMENT CHECK (Reviewer runs arthur_talk on Architect)        │
│  Active roles (Product Manager) check:                           │
│    "Does the architecture satisfy all requirements in the PRD?"  │
│  → If mismatch found: Architect regenerates (up to MAX turns)   │
│  → If MATCH: proceed                                             │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 3: Project Manager                                        │
│  Prompt: PRD + Architecture → Task Plan                          │
│  Output: Ordered file list + required packages + task breakdown  │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  ALIGNMENT CHECK (Reviewer runs arthur_talk on Project Manager)  │
│  Active roles check:                                             │
│    "Does the task plan align with the architecture?"             │
│  → If mismatch: Project Manager regenerates                      │
│  → If MATCH: proceed                                             │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 4: Programmer                                             │
│  Prompt: PRD + Architecture + Task Plan + CODING instructions    │
│  Output: All source code files written to:                       │
│          project/{category}/{name}/code/                         │
│  Note: Programmer's output is NOT alignment-checked              │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 5: Code Tester                                            │
│  Runs: python main.py with 2-second subprocess timeout           │
│  → Timeout (no crash) = PASS (smoke test only)                   │
│  → Import error / crash = FAIL → one repair attempt             │
│  Note: This is NOT FSD-bench evaluation. It only checks          │
│        whether the code runs at all, not whether it is correct.  │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
              Generated code saved to project/ directory
```

---

### 1.4 FSD-bench Evaluation (Separate Post-Generation Step)

The FSD-bench evaluation is a **separate two-stage process** run after RTADev finishes generating code. It is NOT part of the 6-agent pipeline.

```
GENERATED CODE (from project/{category}/{name}/code/)
│
▼
┌─────────────────────────────────────────────────────────────────┐
│  STAGE A: Test Code Generation (automatic_test.py → autogen())  │
│                                                                  │
│  For each project:                                               │
│  Input:  Generated code files (as text block)                   │
│          + TestCases_{name}.md (pre-written test specification   │
│            from FSD-bench dataset)                               │
│  Calls:  GPT-4o-mini to generate testcode.py (unittest format)  │
│  Output: testcode.py saved alongside the generated code          │
│                                                                  │
│  Key: The testcode is generated by reading the ACTUAL generated  │
│       code, so it is tailored to the code's specific structure.  │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  STAGE B: Test Execution (runUnitTest())                         │
│                                                                  │
│  For each project:                                               │
│  Runs: python -m unittest testcode -v                            │
│  Captures: stdout + stderr from unittest runner                  │
│  Parses:   "Ran N tests" → total                                 │
│            "failures=X, errors=Y" → failed/errors               │
│            passed = total - failed - errors                      │
│                                                                  │
│  Computes scores:                                                │
│    soft = passed / total   (fraction of tests passing)          │
│    hard = 1 if passed == total else 0   (all-or-nothing)        │
│                                                                  │
│  Output: baseline_results.csv with per-project scores            │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
              Results saved to FSD-bench/baseline_results.csv
```

---

### 1.5 RTADev Baseline Results

Evaluated on all 80 non-website items (40 game + 40 GUI). Website evaluation was not run as it requires a live browser session.

#### Per-Category Results

| Category | Items | Hard Correct | Hard Accuracy | Soft Accuracy |
|----------|-------|-------------|---------------|---------------|
| Game (Pygame) | 40 | 2 | 0.0500 (5.0%) | 0.2856 (28.6%) |
| GUI (Tkinter) | 40 | 4 | 0.1000 (10.0%) | 0.1874 (18.7%) |
| Website (Flask) | 0 | — | — | — |
| **Overall** | **80** | **6** | **0.0750 (7.5%)** | **0.2365 (23.7%)** |

#### Notable Observations

- Only 6 out of 80 projects passed all their tests (hard=1): `Balls`, `TeamBuilder` (game); `BookshelfManager`, `OfficeStockManager`, `SecretNoteKeeper`, `ShoppingPlanner` (GUI)
- Many failures are due to import/runtime errors (`errors > 0`) where the generated code crashes before any test logic runs
- Game category has higher soft score despite lower hard accuracy — partial test passing is more common
- GUI category has more timeout failures (`DataVisualizer`, `ExpenseComparator`, `TaskTracker`, `TimeTracker`) indicating blocking code that never terminates

---

## Part 2: SkillOpt + RTADev Integration

### 2.1 Why This Integration Was Considered

RTADev's Programmer agent uses a static hardcoded prompt (`CODING` in `write_code_prompt.py`) that never changes regardless of what works or fails. The 6-agent pipeline has no mechanism to learn from its own successes and failures across runs.

SkillOpt (ReflACT) is a skill optimization framework that treats any agent's system prompt as a learnable "skill document" and iteratively improves it through:
- Analyzing trajectories where the agent succeeded and failed
- Generating concrete patch edits to the skill document
- Validating improvements against held-out evaluation items

The hypothesis: **if we inject a skill document into the Programmer's prompt and let SkillOpt optimize that document based on test outcomes, the Programmer should learn to write better-structured, more testable code over time.**

The Programmer was chosen as the optimization target because:
1. It is the only agent whose output quality is directly measured (test scores)
2. PM, Architect, Project Manager produce deterministic-enough outputs at temperature=0.2 that caching them is viable
3. The Programmer already takes all upstream context as input — adding a skill document is a natural extension

---

### 2.2 Integration Architecture

#### What Needed to Be Built

```
SkillOpt Framework                          RTADev System
┌──────────────────────────┐               ┌─────────────────────────┐
│  trainer.py              │               │  6-agent pipeline        │
│  (ReflACT loop)          │               │  (unchanged internally)  │
│                          │               │                          │
│  ┌────────────────────┐  │  injects      │  ┌────────────────────┐  │
│  │  skill.md          │──┼──skill_content┼─▶│  Programmer        │  │
│  │  (learnable doc)   │  │  into prompt  │  │  (only change)     │  │
│  └────────────────────┘  │               │  └────────────────────┘  │
│          ▲               │               │                          │
│          │ edits         │               └─────────────────────────┘
│  ┌────────────────────┐  │
│  │  optimizer (gpt-5) │  │   NEW FILES CREATED:
│  │  (reflect/update)  │  │   SkillOpt/skillopt/envs/rtadev/
│  └────────────────────┘  │   ├── adapter.py      (EnvAdapter bridge)
│                          │   ├── rollout.py       (RTADev runner)
│  ┌────────────────────┐  │   ├── evaluator.py     (FSD-bench eval)
│  │  evaluator.py      │  │   ├── dataloader.py    (items.json loader)
│  │  (FSD-bench tests) │  │   └── skills/initial.md
│  └────────────────────┘  │
└──────────────────────────┘   SkillOpt/configs/rtadev/default.yaml
                               SkillOpt/scripts/prepare_rtadev_data.py
```

#### Data Preparation

A one-time script (`prepare_rtadev_data.py`) converted the 120 FSD-bench `.md` spec files into SkillOpt's required JSON format and created a stratified train/val/test split:

| Split | Items | Game | GUI | Website |
|-------|-------|------|-----|---------|
| Train | 72 | 24 | 24 | 24 |
| Val (selection) | 24 | 8 | 8 | 8 |
| Test | 24 | 8 | 8 | 8 |

#### Key Design Decisions

1. **Upstream caching**: PM, Architect, Project Manager outputs cached after first run per item — only Programmer re-runs each step. Rationale: these agents produce near-deterministic output at temperature=0.2; re-running them every step is expensive and wastes most of the cost on unchanged outputs.

2. **Testcode caching**: FSD-bench testcode.py generated once per item during the first rollout, then cached. Rationale: same testcode across all steps ensures consistent evaluation signal (though this has an important side-effect — see Section 2.6).

3. **Soft metric as gate**: Soft score (passed/total tests) used instead of hard (all-or-nothing). Rationale: with only 8 val items, hard accuracy is too coarse (changes only in steps of 0.125).

4. **Skill target = Programmer only**: The skill document is prepended exclusively to the Programmer's CODING prompt. All other 5 agents run with their original unmodified prompts.

---

### 2.3 Experimental Setup

#### Model Configuration

| Role | Model | Purpose |
|------|-------|---------|
| Optimizer (SkillOpt) | `gpt-5` | Analyzes trajectories, generates skill edits |
| Code Generator (RTADev) | `gpt-4o-mini` | All 6 RTADev agents |
| Test Code Generator | `gpt-4o-mini` | Generates testcode.py for FSD-bench evaluation |
| Optimizer backend | Azure OpenAI (`openai_chat`) | API endpoint |

Auth: Azure OpenAI with API key (`optimizer_azure_openai_auth_mode: api_key`). Note: auth mode must be passed as `--azure_openai_auth_mode api_key` CLI flag — passing via `--cfg-options` without the `model.` prefix does not propagate correctly.

#### Training Configuration

| Parameter | Value |
|-----------|-------|
| Epochs | 3 |
| Steps per epoch | 8 (auto: 72 items ÷ batch_size=10) |
| Total steps | 24 |
| Batch size | 10 items per step |
| Validation (selection) set | 8 items (fixed) |
| Gate metric | soft (fraction of tests passing) |
| Edit budget (max edits/step) | 4 (cosine decay to min=1) |
| Minibatch size (reflect) | 4 trajectories per LLM call |
| Analyst workers | 6 parallel LLM calls |
| Slow update | Enabled (force-accept, unconditional) |
| Meta skill | Enabled |
| Update mode | patch (add/replace/delete rules in skill) |

#### ReflACT Loop (Per Training Step)

```
STEP N
│
├─ [1/6 ROLLOUT] — run RTADev on 10 items
│    For each item:
│    ├─ Load cached upstream (PRD + arch + task plan)
│    │   If not cached: run PM → Align → Architect → Align → Project Manager → cache
│    ├─ Run Programmer with current_skill injected into prompt
│    ├─ Run Code Tester (smoke test)
│    ├─ Load cached testcode.py from data/rtadev/cache/testcode/{item_id}/
│    │   If not cached: read generated code + TestCases.md → call GPT-4o-mini → cache
│    └─ Run unittest → record soft, hard, fail_reason, test_output
│    Result: 10 trajectories (conversation.json per item for reflect stage)
│
├─ [2/6 REFLECT] — optimizer analyzes trajectories
│    ├─ Separate into failures (hard=0) and successes (hard=1)
│    ├─ Split each group into minibatches of 4
│    └─ Per minibatch (parallel, up to 6 workers):
│        Optimizer reads: spec + generated_code + test_output + current_skill
│        Outputs: PATCH edits to the skill document
│        (failure batches → analyst_error prompt)
│        (success batches → analyst_success prompt)
│
├─ [3/6 AGGREGATE] — merge all patches
│    Hierarchically merges failure patches + success patches
│    Failure patches weighted higher than success patches
│
├─ [4/6 SELECT] — pick top edits
│    Optimizer ranks all proposed edits
│    Keeps top-L edits (L = current edit budget from cosine schedule)
│
├─ [5/6 UPDATE] — apply edits
│    Applies selected edits to current_skill.md → candidate_skill.md
│    Protected region (SLOW_UPDATE_START...END) is NOT modified here
│
└─ [6/6 GATE] — validate
│    Runs candidate_skill on 8 fixed validation items
│    ├─ candidate_soft > current_best_soft → ACCEPT (update current skill)
│    │   If also candidate_soft > best_score → ACCEPT_NEW_BEST (update best skill)
│    └─ candidate_soft ≤ current_best_soft → REJECT (discard candidate)

[END OF EPOCH] SLOW UPDATE
    Analyzes longitudinal pairs across all steps of the epoch
    Generates meta-patterns from what succeeded/failed across the epoch
    Force-injects into BOTH current_skill AND best_skill (no gate — unconditional)
```

#### Initial Skill

The initial skill (`skillopt/envs/rtadev/skills/initial.md`) contained handcrafted rules in four sections:
- **General Rules**: file ordering, delimiter conventions, no placeholder stubs
- **Pygame Game Development**: game loop structure, FPS constant, save/load pattern
- **Flask Website Development**: root route, data loading at startup, template existence
- **Tkinter GUI Development**: single mainloop, geometry manager consistency, button binding
- **SLOW_UPDATE block**: empty at start, filled by slow update LLM after each epoch

#### Validation Gate Policy

- Metric: soft score on 8 fixed val items
- Policy: candidate must score **strictly greater than** current best
- Best skill tracking: only updated on `accept_new_best` action
- Slow update: **force-accept** — injected into `best_skill` in memory unconditionally, bypassing the gate

---

### 2.4 Training Run Results

**Run directory**: `outputs/skillopt_rtadev_gpt-5_20260613_190451`
**Wall time**: 53,189 seconds (~14.8 hours)
**Total tokens**: 697,866 (prompt=378,382, completion=319,484, optimizer calls=104)

#### Gate Decision Summary

| Epoch | Steps | Accepts | Rejects | Skips | Best score at epoch end |
|-------|-------|---------|---------|-------|------------------------|
| 1 | 8 | 0 | 8 | 0 | 0.3583 |
| 2 | 8 | 0 | 8 | 0 | 0.3583 |
| 3 | 8 | 0 | 6 | 2 | 0.3583 |
| **Total** | **24** | **0** | **22** | **2** | **0.3583** |

The validation gate best score (0.3583) was set at Step 0 (initial skill baseline on 8 val items) and never improved across all 24 steps. `best_origin` remained `"initial_skill"` throughout.

#### Final Test Evaluation Results (24 test items)

| | Game (8) | GUI (8) | Website (8) | Overall (24) |
|---|---------|---------|-------------|-------------|
| **Initial skill** | | | | |
| Hard | 0/8 = 0.000 | 2/8 = 0.250 | 0/8 = 0.000 | 2/24 = **0.083** |
| Soft | 0.374 | 0.542 | 0.000 | **0.305** |
| **Best skill** | | | | |
| Hard | 0/8 = 0.000 | 0/8 = 0.000 | 0/8 = 0.000 | 0/24 = **0.000** |
| Soft | 0.202 | 0.198 | 0.000 | **0.134** |
| **Delta** | | | | |
| Hard | 0.000 | **-0.250** | 0.000 | **-0.083** |
| Soft | **-0.172** | **-0.344** | 0.000 | **-0.172** |

**Result: The best skill regressed on every metric compared to the initial skill.**

---

### 2.5 Analysis: What Went Wrong and Why

#### Problem 1 — Testcode Cache Mismatch (Root Cause)

This is the most fundamental flaw in the current integration design.

The testcode.py for each item is generated by reading the **actual generated code** as context, then asking GPT-4o-mini to write unittest tests for it. This testcode is then **cached permanently**.

```
Step 1 rollout:
  Programmer (initial skill) generates code with simple flat architecture
  → evaluator generates testcode.py that tests flat architecture methods
  → testcode cached

Step 2-24 rollouts:
  Programmer (evolved skill) generates code with different architecture
  → evaluator finds cached testcode.py → reuses it
  → testcode still tests flat architecture that no longer exists
  → new code fails tests due to structural mismatch, not logical errors
```

This means the optimizer's reflect stage analyzes failures caused by structural mismatches — and generates edits to fix problems that are actually artifacts of the caching design. The training signal is fundamentally corrupted.

#### Problem 2 — Slow Update Force-Injected into Best Skill

The slow update after each epoch generates 12 detailed patterns (from longitudinal analysis of training failures) and force-injects them into both `current_skill` and `best_skill` in memory. This bypasses the validation gate entirely.

What the slow update added (after epochs 2 and 3):
- Headless core classes (no tkinter/pygame imports in core logic)
- Explicit `step()`/`tick()` methods for deterministic state advancement
- `create_app()` factory pattern for Flask
- Specific mechanics for memory games, Space Invaders, countdown timers
- Mandatory `seed` parameters for all stochastic behavior

These patterns are abstractly correct but caused the Programmer to write **more complex, architecturally split code** — exactly the architecture that the cached testcodes (written for simpler monolithic code) cannot test correctly.

The `best_skill` used in the final test evaluation is therefore: **initial skill + 2 rounds of slow update content** — not a gate-validated improvement. This is what caused the hard accuracy to drop from 0.083 → 0.000.

#### Problem 3 — Zero Gate Accepts Across All 24 Steps

Every one of the 22 regular step proposals was rejected. Possible reasons:
- Validation set of only 8 items is too small and high-variance — genuine skill improvements may not register on exactly these 8 items
- The optimizer's edits were theoretically sound but changed code architecture in ways that conflicted with cached testcodes (same root cause as Problem 1)
- The reflect stage was analyzing the wrong failure type (structural mismatch vs. logical error)

#### Problem 4 — Upstream Caching Freezes Context

The PM/Architect/Project Manager outputs are cached after the first run and never regenerated. This means the Programmer always works with the same PRD, architecture diagram, and task plan — regardless of how the skill evolves. If the skill teaches the Programmer to request or expect a different architecture (e.g., separate core/UI classes), the frozen architecture document from epoch 1 never provides that context.

---

### 2.6 Next Steps to Improve the Pipeline

#### Fix 1 — Regenerate Testcodes When Architecture Changes (Highest Priority)

The testcode cache must be invalidated when the skill causes architectural changes. Options:
- **Delete testcode cache** at the start of each training run so testcodes are regenerated with each step's actual code
- **Per-step testcode generation** (no caching at all) — more expensive but eliminates mismatch
- **Detect structural change** — hash the generated code's class/function signatures; if they differ from the cached version, regenerate testcode

#### Fix 2 — Gate the Slow Update

Remove the force-accept behavior for slow update. Run the slow update content through the same validation gate as regular step edits. If the slow update doesn't improve the 8 val items, it should be rejected — not force-injected into `best_skill`.

Alternatively: inject slow update only into `current_skill`, never `best_skill`. Let `best_skill` remain purely gate-validated.

#### Fix 3 — Larger Validation Set

`sel_env_num: 8` is too small for meaningful gate decisions with a soft metric. With 8 items and website scoring 0 always, the effective granularity is 1/16 per non-website item. Increase to 16-24 items, or exclude website from gate evaluation since they always score 0.

#### Fix 4 — Do Not Cache Upstream

Allow PM, Architect, Project Manager to re-run each step. This is more expensive but allows the full pipeline to respond to skill guidance. If the skill teaches the Programmer to expect a certain architecture, the upstream agents should also receive that context.

#### Fix 5 — Fix Website Evaluation

Website items always score 0 because they require a live browser session (Flask + Selenium). They dilute every metric. Options:
- Exclude from training entirely (run on game + GUI only, 48 items)
- Implement a lightweight Flask evaluation using the `test_client()` context manager instead of a real browser

#### Fix 6 — Increase Batch Size and Training Duration

With batch_size=10 and 72 train items, only ~10/72 items are seen per step. The optimizer sees limited diversity per step. Increasing batch_size to 20-24 would give the reflect stage richer signal per step.

---

### 2.7 Is This Integration Approach Correct and Generalizable?

#### Where the Approach Is Sound

The core concept — injecting a learnable skill document into a code agent's prompt and optimizing it via SkillOpt — is architecturally correct and has been demonstrated to work in SkillOpt's other environments (SearchQA, ALFWorld, etc.). The ReflACT loop is designed exactly for this type of iterative refinement.

For a different code generation agent that:
- Uses a single stateless call (no ClassVar shared state)
- Has an evaluation harness that re-evaluates from scratch each time
- Works with code that can be functionally tested without structural assumptions

...this integration approach would work well. The ReflACT loop is environment-agnostic.

#### Where RTADev Specifically Creates Problems

| Issue | RTADev-specific? | Generic code agent problem? |
|-------|-----------------|----------------------------|
| ClassVar shared state (Team.all_messages) | Yes — requires mutex and manual reset | No — most agents use instance state |
| Testcode generated from actual code (structure-dependent) | Partially — FSD-bench testcodes are spec-derived | Partially — depends on benchmark design |
| Upstream context frozen by caching | Design choice we made | Avoidable |
| Website items unTestable | FSD-bench specific | Not general |

#### Verdict

The integration is architecturally valid. The failures in this experiment are **implementation-level problems** (testcode cache design, slow update behavior) rather than fundamental incompatibility between SkillOpt and code generation agents. With the fixes described in Section 2.6 — particularly regenerating testcodes per step — the approach has a reasonable chance of producing genuine skill improvement.

The integration would be more directly applicable to a code agent that uses a single-turn prompt (like a direct GPT-4o call with a system prompt) rather than a multi-agent pipeline with shared mutable state. RTADev's ClassVar architecture adds coordination overhead that is specific to this system.

---

## Appendix: Key Files Modified / Created

### RTADev (unchanged prompts, minimal modification)
- `RTADev/agents/programmer.py` — `go()` accepts `skill_content` parameter; uses `CODING_WITH_SKILL` prompt when non-empty
- `RTADev/prompt/write_code_prompt.py` — added `CODING_WITH_SKILL` template that prepends skill content

### SkillOpt New Files
- `skillopt/envs/rtadev/adapter.py` — EnvAdapter bridge between SkillOpt trainer and RTADev
- `skillopt/envs/rtadev/rollout.py` — orchestrates RTADev per item; handles upstream caching, testcode caching, conversation.json format
- `skillopt/envs/rtadev/evaluator.py` — FSD-bench testcode generation + unittest execution
- `skillopt/envs/rtadev/dataloader.py` — loads train/val/test splits from items.json
- `skillopt/envs/rtadev/skills/initial.md` — handcrafted initial skill document
- `configs/rtadev/default.yaml` — training configuration

### SkillOpt Modified Files
- `skillopt/gradient/reflect.py` — fixed UnicodeEncodeError (→ replaced with ->); `conversation.json` format required for reflect stage
- `skillopt/gradient/aggregate.py` — fixed UnicodeEncodeError
- `skillopt/engine/trainer.py` — fixed UnicodeEncodeError
- `skillopt/optimizer/slow_update.py` — fixed UnicodeEncodeError
- `scripts/train.py` — RTADev registered in ENV_REGISTRY

### Data
- `data/rtadev/train/items.json` — 72 training items
- `data/rtadev/val/items.json` — 24 validation items
- `data/rtadev/test/items.json` — 24 test items
- `data/rtadev/cache/upstream/{item_id}/` — cached PM/Arch/PM outputs
- `data/rtadev/cache/testcode/{item_id}/testcode.py` — cached FSD-bench test files

---

*Report based on experimental run `skillopt_rtadev_gpt-5_20260613_190451`, wall time 53,189s, 697,866 tokens consumed.*
