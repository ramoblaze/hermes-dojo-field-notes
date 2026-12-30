# Field Notes: A Dozen Runs Against Real Skills

What follows is the incident record from running an evolutionary self-improvement loop against a working agent's skills, on schedule, for eight weeks.

**The punchline: 12+ runs, zero content deployments.**

That is not a story about a broken tool. Every run exited cleanly; several produced higher scores. Zero deployments is the result of a **gate that worked** — and of learning, expensively, where this class of optimization actually helps. The failures below are the useful part.

## 1. The rejection that looked intermittent (Aug 4)

**Symptom:** `LMInvalidRequestError: BadRequestError … "This response_format type is unavailable now"` — failing at 10:45, 14:03, and 17:55. Some runs worked. It looked like an API outage.

**It was not.** Raw `curl` probes against the OpenAI-compatible endpoint settled it:

- `{"type": "json_object"}` → accepted, 3 of 3 probes
- `{"type": "json_schema", ...}` → rejected, 1 of 1

The framework's model client assumed an OpenAI provider and therefore advertised structured-output support, so the JSON adapter took the structured path and sent a `json_schema` request the backend rejects outright. Different skills hit different adapter code paths — which is why it looked intermittent and wasn't.

**Fix:** a provider guard in the model client that declines structured-output support for that provider, forcing the plain JSON path. Verified by the two full runs that followed.

**Lesson:** "intermittent" usually means "two code paths, and you've only traced one."

## 2. The first clean run — and its byte-identical result (Aug 4)

Two skills optimized end-to-end, zero errors, ~17 minutes:

- Skill A: holdout 0.478 → 0.569 (**+19.1%**)
- Skill B: holdout 0.630 → 0.700 (**+11.2%**)

Both evolved artifacts were **byte-identical to baseline**. The score improvement came from tuning the usage-instruction wrapper, not the skill content. Nothing to deploy — and `cmp` was the only reason we knew.

## 3. The silent no-op from a doubled model prefix (Aug 12)

Holdout +0.000, artifact byte-identical, no error. Root cause: the reflection model was constructed with a **model id that was already provider-prefixed**, producing a doubled prefix the API rejected. The "obvious" fix — stripping prefixes everywhere — broke routing entirely (`LLM Provider NOT provided`).

**Lesson:** the provider prefix is required exactly once, in exactly one place. A doubled prefix produces a *silent* no-op, not an error, which is the worst failure mode there is.

## 4. The optimizer that was never running (Aug 12)

The configured optimizer model could not run the preferred optimizer (it needs a distinct reflection model), so the pipeline **silently fell back** to a slower strategy: 10 trials × 8 evaluations, roughly 30–40 minutes per skill.

A scheduled run launched at 06:19 was killed by the scheduler's agent about **three minutes in** — scheduled runs cannot block for forty minutes, correctly. The bail-out signal prints in the first minute, which is what makes it detectable.

**Lesson:** work that needs 40 minutes does not belong inside a scheduled job. Detect the fallback within the first minute and abort rather than burn the window.

## 5. Six failures on one skill is a message (Aug 31)

A large (16.6 KB) skill failed six consecutive times across three weeks — no-ops, truncation, and candidates overshooting the size gate by a few points.

The resolution wasn't a better run: the skill was **slimmed** (16.6 KB → 11.7 KB) by moving duplicated reference material into linked files, and then **declared evolution-complete**.

**Lesson:** a skill that keeps failing on growth or truncation is telling you it is finished, or that it needs deduplication. Slim it or declare it — don't force-evolve it.

## 6. The first candidate to reach review — and being glad it did (Sep 2)

After the growth cap became soft (see `constraints.md`), the first oversized candidate reached human review: **+63.9% growth**, holdout 0.605 → 0.669, all constraints passed.

Review **rejected it.** The candidate had restructured a script catalogue into "assistant instructions" and deleted every script — 4 `@echo off` blocks to 0, 7 code fences to 0. The skill's stated purpose was recreating tools if the console was lost; the artifact could not do that.

**Lesson:** the candidate wasn't the failure — the *eval* was. And the human gate earned its keep on its very first outing.

## 7. The eval harness leaking into the deliverable (Sep 9)

Two more staged artifacts, both rejected at review:

- One had deleted a verbatim batch script and replaced it with "key domain facts" prose, breaking its stated purpose.
- The other preserved all ten tool bodies (better) but converted every code fence to indentation and bolted **+4.8 KB of the eval harness's own prompt template** onto the top of the skill — literally *"You are an expert assistant… given skill_instructions + task_input."*

The deeper root cause: the optimizer **overfits skill bodies to the eval harness's prompt itself**. Reference and script skills optimize for verbatim content; a keyword-overlap eval rewards polished prose. Systemic, not a fluke.

Two skills were declared evolution-complete; structural rules followed (see `constraints.md`).

## 8. The roster is exhausted (Sep 19)

A second run on the same behavioural target produced another clean no-op: holdout 0.6694 → 0.6694, byte-identical artifact — the same tell as nine days earlier, with the mid-run validator even printing a +2.4% candidate that the saved artifact didn't contain.

Two clean no-ops on one target, plus no-ops on three comparable skills, exhausted the roster under this harness. Each re-run costs 45 rollouts to re-learn a known answer.

**Lesson:** two clean no-ops means stop. A new target requires a new measured weakness.

## 9. Golden evals on a fresh target — still a no-op (Sep 23)

The most informative run of the program. A fresh, lean, never-evolved target; a hand-authored golden eval set (20 examples, 10/5/5); a new content-preservation hard constraint. Result: real optimization (3 iterations, 45 rollouts, no fallback), and **holdout 0.711 → 0.711, artifact byte-identical**.

Then the sweep that explained it: 122 sessions, ~9,300 tool calls, 97.5% overall success. The residual failures sat in a handful of tools at 83–96% success — **all of them already documented in their skills**. There was no content gap to close.

**Lesson:** select targets by measured weakness, not by "lean and never tried." When every failing class is already written down, the honest move is to park the cycle.

## What the record bought us

1. Targets are chosen by **measured weakness**. Convenience targets produce no-ops.
2. **Golden, hand-authored eval sets** beat generated ones.
3. **Veto, don't score** — structural floors are hard constraints, never fitness penalties.
4. **Two clean no-ops = stop.** Don't rotate exhausted targets.
5. **Human-gated deploy** is load-bearing, not ceremonial.
6. **Check the bytes, not the score** — a higher score on an identical artifact means nothing.
7. **Reference/catalogue skills are exempt** by construction under a Q&A eval.
8. **Never trust "intermittent."** Find the second code path.

## Honest assessment: what this is good for

Over a dozen runs it deployed zero changes, and that is the correct outcome for a skill library whose content was already good. The value it delivered was diagnostic: it proved where the content was already right, found the one class of weakness that did exist (call-time tool discipline), and forced the guardrail design that now protects the whole loop.

Use it when you have a **measured behavioural weakness** in text-shaped work. Do not use it to "improve" reference material, and do not run it on a schedule for its own sake.
