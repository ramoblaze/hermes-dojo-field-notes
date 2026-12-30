# Constraints: Veto, Don't Score

An optimizer will trade away anything you price. Constraints that exist as *penalties inside the fitness function* get spent as currency: a candidate can lose content and buy back more than it lost in eval score. Constraints that exist as **vetoes** cannot be traded, because no score is consulted.

That distinction is the whole design.

## Why a growth cap nearly killed the program

The original policy hard-rejected any candidate that grew the skill by more than 20%.

What actually happened:

- Three **valid** skills were rejected purely on size (+67%, +71%, +70%) — frontmatter intact, structure sound.
- The size validation ran at step 7 with an early return, so **holdout scoring never ran** on those candidates. The program could not measure what it was rejecting.
- Meanwhile, every evolution that was ever *accepted* had shipped +0.0% or negative growth.

So "grow" was an impossible move for the optimizer, and the gate was discarding the only candidates that changed anything. The cap was measuring the wrong thing at the wrong time.

## The policy that replaced it: score first, veto later

1. **Score first.** Holdout scoring now runs for *every* candidate, including hard-blocked ones. You always learn what the gate cost you.
2. **Growth is soft.** Greater than 20% growth raises a **warning**; greater than 50% raises a loud warning. Neither vetoes.
3. **Bloat is priced, not banned.** A soft verdict penalty ramps from 0 to 0.05 as growth goes from 20% to 100%+. A raw gain must clear that penalty to be called an improvement — so bloat looks expensive while substance still passes.
4. **Hard vetoes only where the artifact is broken:** invalid skill structure, empty body, or an absolute maximum size cap.
5. **Every run writes a full timestamped output directory**, including warned runs. Rejections you can inspect are cheap; rejections you can't are expensive.

The principle: **let an oversized candidate reach human review** rather than auto-killing it. On the first run under this policy, a +63.9% candidate reached review — and review caught that it had converted a script catalogue into Q&A prose and deleted every script. The gate was never needed; the reviewer was.

## The content-preservation constraint

Added after that incident: structural floors that a candidate may not go below.

- Code-fence count must not decrease.
- Table-row count must not decrease.
- Directive/procedure line count must stay at or above a floor.

Deterministic, structural, and unarguable — no model judgement involved. Verified against a known-bad candidate: a prose-only restructuring of a skill with 24 directive lines produced 8 (floor 21) and was **hard-blocked**.

**Verification note worth copying:** on the run where the constraint was introduced, it *passed* — but it passed on the unchanged body, so the veto path was never exercised. A constraint that has never fired is an untested constraint. Test it deliberately against a candidate you know is bad.

## Reference, catalogue, and script skills are a different case

The clearest structural finding in the record: **a reference/catalogue skill cannot be improved by this kind of loop under a Q&A-style eval.**

The mechanism is a mismatch, not a bug. The eval scores answers to generated questions. A catalogue optimized against that eval is rewarded for polished prose and **penalised for nothing** when it loses reference content — so the optimizer eats the catalogue to answer questions better. One candidate deleted every script in a ten-script toolbox ("recreate any tool from scratch if the console is lost" → an artifact that cannot do that); another converted verbatim batch scripts into "key facts" prose and code fences to indentation.

Rules that came out of it:

- Reference/catalogue/script skills are **exempt** from behavioural evolution, and if a dream target is a catalogue, redirect *before* launching — don't wait for four more false positives.
- If a skill keeps failing on growth/truncation, that is the skill telling you it is done (or needs its reference material moved to linked files). Slim it, or declare it complete.
- Only *behavioural* skills — where prose actually is the deliverable — are worth evolving under this harness.

## Instrumentation to record per run

`growth`, `growth_penalty`, `adjusted_improvement`, `growth_warnings[]`, constraint pass/fail per constraint, baseline vs candidate holdout scores, and the output directory path. A run you cannot re-inspect is a run you will have to repeat.
