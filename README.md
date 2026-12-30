# Hermes Dojo — Field Notes from Running a Self-Evolution Loop in Production

> **Status: v1 — the loop is parked.** Last run Sep 2026: no skill in the library showed a measured content weakness, so the cycle was parked rather than run for its own sake.

Practical notes from running an evolutionary self-improvement loop — [**hermes-agent-self-evolution**](https://github.com/NousResearch/hermes-agent-self-evolution) (DSPy + GEPA) — against a real agent's skills, on schedule, for about a dozen runs.

**The framework is not ours and is not in this repo.** This repo is the part the framework's docs cannot give you: *what actually happens* when the loop runs against skills that matter, repeatedly, unattended, on a machine you depend on.

## The headline lessons

**1. Only evolve skills that have a *measured* weakness.**
Skills that answer questions from a catalogue (reference material, "here are the commands") have nothing to optimize — a large batch of candidates against such a skill produced pure no-ops. Optimization needs a behavior that can be measured and missed.

**2. Golden evals, not self-generated ones.**
When the harness generates its own test cases, the tests inherit the doc's phrasing, and candidates win by restating the wrapper instead of improving the content — a signature worth learning to spot. Hand-built "golden" eval sets with held-out cases catch this; holdout performance is the only number that matters.

**3. Veto, don't score.**
Content preservation belongs in **hard constraints**, not in the fitness function. Structural floors (code-fence count must not decrease, directive lines must not drop below a floor, size caps) are deterministic and unarguable. Fitness-based penalties get *traded off* by an optimizer; a veto cannot be.

**4. The overfit signature is gains that evaporate on holdout.**
Run-to-run gains on the training set with flat or negative holdout performance is the tell. Track both or you will ship a regression with a nice score attached.

**5. Human-gated deploy is not optional.**
Nothing this loop produces is deployed automatically. Candidates land in a timestamped output directory for diff review, and deploys are a deliberate copy after review. The failures caught at that gate — including a candidate that would have deleted an entire script catalogue — are why the gate exists.

**6. Separate text-work from world-work.**
The dreaming process must be *structurally* unable to take real-world action: its tool surface is a local pipeline writing candidate files, nothing more. Side-effecting tools are a different capability class behind their own approvals, and session-scoped approvals never persist into a background run. See [`docs/safety-model.md`](docs/safety-model.md).

## What's in here

- [`docs/safety-model.md`](docs/safety-model.md) — why a self-improvement loop cannot touch reality: guardrails → approval → reversibility
- [`docs/eval-design.md`](docs/eval-design.md) — building eval sets that can't be gamed; how to pick a target by measured weakness
- [`docs/constraints.md`](docs/constraints.md) — the veto model, the structural floors, and why reference skills are exempt
- [`docs/field-notes.md`](docs/field-notes.md) — the run record: a dozen runs, zero deployments, and everything that went wrong

## Provenance & credit

- Framework: [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) — MIT
- This write-up stands on its own: no upstream PR was opened. Upstream has since added its own content-retention and holdout-gate machinery; these notes are about *running* the loop, not about upstream code.
- No client data, personal data, infrastructure inventory, or credentials appear anywhere in this repository. Every example is synthetic.
