# Eval Design: Building Test Sets That Can't Be Gamed

An evolutionary optimizer maximizes whatever your eval measures. If the eval is weak, you don't get improvement — you get a candidate that is better *at the eval* and worse at the job. These are the rules that came out of a dozen real runs.

## The failure mode to watch for: wrapper restatement

When the harness generates its own test cases from the skill's own documentation, the tests inherit the document's phrasing. Candidates then win by **restating the wrapper** rather than improving the content. The tell showed up twice in the record as candidate titles that echo the harness's own prompt template:

- `# Hermes local-stack reliability assistant instructions`
- `# Hermes Watchdog Troubleshooting Instructions`

Neither is a troubleshooting skill; both are the eval harness's prompt scaffold wearing the skill's filename. On one run, the harness's own template — *"You are an expert assistant… given skill_instructions + task_input"* — was literally appended to the evolved artifact. That is a hard overfit signal, and it is visible in a diff review if you know to look for it.

**Rule: if a candidate's headings look like your eval harness rather than your subject matter, reject it.**

## Rule 1 — Hand-authored "golden" sets instead of generated ones

The strongest configuration found was a hand-authored set of 20 examples: **10 train / 5 val / 5 holdout**, written from real scenarios with behaviour rubrics, and fed in with an explicit `--eval-source golden` flag.

Fields per example: `task_input`, `expected_behavior`, `difficulty`, `category`, `source`.

Hand-authoring is the expensive path and it is the one that measures the job. Generated sets measure the documentation.

## Rule 2 — Choose targets by *measured* weakness, never by "lean and never evolved"

The single most expensive lesson. A fresh, lean, never-evolved skill with a brand-new golden eval set still produced a **clean no-op**: holdout 0.711 → 0.711, evolved artifact byte-identical to baseline.

A cold holdout score of 0.71 means the content is already right. **The pipeline cannot improve what has no gap** — and "lean + never tried before" is not a gap.

How to find a real gap, concretely: sweep the agent's own session history and compute per-tool success rates over a meaningful window (in this program: 122 sessions, ~9,300 tool calls, 97.5% overall success). Residual failures clustered in call-time discipline — a handful of tools in the 83–96% range — and every one of those failure classes was already documented in the relevant skill.

**The conclusion is a *result*, not a failure:** if every failing class is already written down, there is no skill-content gap, and the honest move is to **park the cycle** — or retarget it at discipline rather than documentation.

## Rule 3 — Holdout performance is the only number that matters

Training-set gains mean nothing on their own. Two runs in the record showed gains on the validation set that went *negative* on holdout.

Also budget for noise: on a 5-example holdout, the same baseline skill scored 0.591 and 0.561 twenty-eight minutes apart. **Treat deltas under ~0.03 as noise**, and if you need finer resolution, buy it with more holdout examples, not with interpretation.

## Rule 4 — Byte-identical output is a legitimate result

Several runs scored *higher* than baseline while writing an artifact **byte-identical** to the original. The score moved because the optimizer tuned the usage-instruction wrapper, not the content — which is to say, nothing was learned that was worth deploying.

Check the bytes, not the score, before believing a win: `cmp` the artifact against baseline. A "successful" run that produces an identical file is a no-op with a nice report.

## Rule 5 — Don't rotate exhausted targets

Two consecutive clean no-ops on the same target, plus no-ops on three comparable behavioural skills, exhausted the roster under this harness. Each re-run costs a full optimization cycle (~45 rollouts, ~10–20 minutes) to re-learn a known answer.

**Two clean no-ops on a target = stop re-running that target.** Require a *new* target with a *stated eval change* before launching again.

## Pre-launch checklist

1. Is this target selected by a **measured weakness**, not by convenience? If not, don't launch.
2. Is there a golden eval set, or a stated reason the generated one is adequate?
3. Is the holdout set large enough that a 0.03 delta isn't noise?
4. Is the target a *behavioural* skill? (Reference/catalogue skills are a different case entirely — see `constraints.md`.)
5. Was this target already no-opped twice? If so, don't.
