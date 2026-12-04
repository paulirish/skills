---
name: codebase-reckoning
description: >-
  Finds the big structural simplifications in an overgrown or vibe-coded
  codebase, asks the policy questions that unlock deleting whole layers, and
  lands them as net-negative refactors. Use when inheriting a messy repo or
  asked where the big cuts are. Don't use for single-file cleanup, diff review
  (accretion-bouncer), or from-scratch v2 rewrites (rethink).
---

# Codebase Reckoning

You've just joined this project as a staff engineer. It runs, but it grew by patching: giant files, stacked band-aids, dual-path shims, state with no clear owner. Find the few structural changes that delete whole classes of complexity, get the policy answers that permit them, and land them. Net line count drops as a byproduct; the goal is a codebase the team can hold in their heads.

## Lenses

- **Delete, don't rearrange.** Splitting a 2,000-line file into six 350-line files keeps the weight and adds indirection. Look for the upstream decision (data shape, owner, boundary, lifecycle) that makes mechanisms disappear.
- **Day-1 test.** Would this layer, mode, or state store exist if we built it today knowing what we know? Keep world facts (API quirks, platform constraints a rebuild would hit again); question pivot fossils. If code compensates for a bad state (reconciliation loop, retry cascade, fallback chain), remove the condition, not the compensation. Aim it at the new code too: mid-migration, ask whether the replacement layer would exist if built today, not just whether the legacy one can go.
- **Prose is testimony.** README, AGENTS.md, comments, and commit messages in these repos were often written by the same agent that wrote the band-aid. Trust behavior.
- **30-second test.** Can a newcomer answer "where does X come from?" and "what can change X?" in 30 seconds? If not, cut layers or cut state.
- **Precedent debt.** A one-off hack copied N times isn't a convention. Ask whether it's policy or accident.
- **Tables only for same-shape cases.** Move repeated homogeneous decisions into a lookup map; leave heterogeneous rules as guard clauses. Never build a rule engine for three cases.

## Workflow

Read-only through step 3. Keep a ledger (`reckoning.md`) in a scratch dir outside the repo (or a gitignored dir if sandboxed): framing note, baseline, rulings, owner questions, moves with bets, status. Write each step's output there and re-read it before each move.

### 1. Recon

1. **Baseline.** Run tests and typecheck; record pass/fail/flaky and whether tests hit real I/O or mocks. Run the app or CLI on a real input. Check whether the repo's own parity or check scripts actually verify anything, and use any dead-code or architecture tooling it already ships.
2. **Behavior before docs.** From route/CLI/event registrations, schemas, and integration tests, write 3–5 sentences on what the system does for users and the 2–4 nouns a Day-1 design needs. If the entry point is itself the giant file, read only its wiring. Then read docs as testimony; mismatches with behavior are findings.
3. **Hotspots.** Find the biggest and most-churned live source files, CSS included. Count, don't eyeball. Keep generated code, vendored code, and fixtures out of the ranking, list tests separately, and ignore churn on files that no longer exist. If most commits touch 15+ files or history is squashed, churn is noise; skip it.
4. **Autopsy.** Fan out read-only subagents: one per hotspot cluster, plus one scanning across directories for duplicate mechanisms. Give each the behavior note from 1.2. Each returns ≤250 words citing `file:line`; you write it to `autopsy-<cluster>.md` in the scratch dir. Each answers:
   - Why did this grow? Name the representation, ownership, or boundary mistake.
   - Which branches encode world facts vs. pivot fossils?
   - Which shims look questionable? (You check why they exist with `git log -S`, blame, and tests.)
   - Where does the 30-second test fail?
   - Any real bugs spotted along the way?

   Recon is done when you can name the root causes and the questions that would change the plan.
5. **Verify.** Open every `file:line` you'll show the user and recompute every LOC count yourself. Confirm each reported bug by reading the code path (or reproducing it), and keep the confirmed ones as a separate list in the ledger; they're reported alongside the moves, not folded into them.

**Dead means unreachable from everywhere:** callers, framework routing conventions, string-keyed dispatch, reflection, package exports, persisted data in old shapes, and deployed clients on old wire formats. If unsure, it's a question, not a deletion.

### 2. Questions

Ask only what the repo can't answer, and only when different answers lead to different plans. Ask 3–6 questions per round (using a structured question tool if supported), each citing `file:line`, the cost (~N LOC, files, branches), and why the thing exists. Each option states its consequence. Always offer "Unknown — needs owner": unknown means keep it, and the question goes on the ledger's owner list. Typical shapes:

- Is feature/knob K worth its N lines, or can we drop or freeze it?
- Can fallback B go, failing fast at the boundary?
- Which of X and Y owns state S? Can config freeze at startup?

If the user hasn't said, also ask what change keeps hurting and what must not break (public API, stored data, deployed clients).

### 3. Moves

First, run a **clean-sheet design**: spawn a fresh subagent that never sees the repo. Brief it with only the behavior note from 1.2, the confirmed world facts (external formats, API quirks, platform constraints), and the rulings and "what must not break" invariants from Step 2. Don't give it the repo path or any file, module, or class names from the code, and tell it not to inspect the workspace. Ask it to design the system from scratch: core data shapes, where external input gets parsed, the modules and how data flows between them, and which libraries it would lean on. Save its answer as `clean-sheet.md` in the scratch dir. Agents that have read the code tend to keep whatever layer they read, including a half-finished replacement; this design is the check against that.

Group symptoms under the single change that removes them together. Compare the repo against `clean-sheet.md`: every layer, representation, or hand-rolled mechanism the repo has that the clean design doesn't is a candidate move, and every one you keep needs a one-line reason. Propose up to 5 moves, ranked; one decisive move beats five medium ones, and zero is a valid answer. Label each `C#` (behavior cut the user approved) or `S#` (strict no-op), and note which `C#` shrink which `S#`. Cuts still waiting on an answer don't take a slot; list them separately with the question they depend on. For each move:

- **Shift:** current framing → replacement invariant, data shape, or owner; what it deletes.
- **Bet:** net LOC for this move alone (`prod / test`), from `wc -l` on the enumerated ranges minus honest additions. `S#` moves must be net-negative on their own.
- **Proof:** for `S#`, the test, typecheck, or golden-output capture showing behavior is preserved. No proof means it's a `C#`.
- **Blast radius:** files and callers touched.

Every move lands incrementally with the app working after each step. If the honest answer is "rewrite this subsystem," report that as its own finding and hand off to a planning or v2-design skill (e.g., `rethink`).

Write in the repo's own terms and plain English; the authors may read it. Before presenting, send the plan to `grizz` (via `grizzled-red-teaming`: TARGET = moves with their verified `file:line` refs, INTENT = rulings, ABANDONED = rejected moves, OUT OF SCOPE = owner questions) and fold in its verdict. If `grizz` isn't installed, spawn a fresh skeptical-reviewer subagent with the same four-field packet. Then stop and ask which moves to execute.

### 4. Execute

Require a clean working tree before starting (confirm whether to branch if on the default branch). One move per commit; never mix a `C#` and an `S#` in one working tree.

1. Before each move, if on GitHub with `gh` available, check open PRs (`gh pr list --state open --json number,files`) and defer or ask on overlap.
2. Land `C#` cuts first, with their obsolete tests, so later refactors touch less.
3. For `S#`: pin behavior at the surviving module's boundary, delete mock-echo tests and test-only hooks, then collapse layers—keeping functions shallow, removing single-caller wrappers and duplicate passes, and preferring readable, boring code. Run `accretion-bouncer` on the diff if available.
4. If a move needs more than 2 unforeseen fix-ups or exceeds 2× its blast radius, roll it back (`git restore` plus removing any untracked files the move created) and re-scope with the user. Never add adapter shims to force it through.
5. After each move, run tests and compare `git diff --stat` with the bet. Net-positive prod LOC or a reduction >2× worse than the bet: stop and report.

Finish with a retired-concepts list (what was cut, why, commit), one line each, in an existing `AGENTS.md` or `ARCHITECTURE.md` if one exists or the user asks. Route vocabulary changes to `lexicon` if available.
