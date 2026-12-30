# The Safety Model: Why a Self-Improvement Loop Cannot Touch Reality

The question that prompted this document: *"How do you handle the confirmation logic so it doesn't accidentally book a rogue appointment while dreaming?"*

The answer is architectural, not procedural. **"Dreaming" is text-work; acting on the world is a separate capability class with its own gate.** The loop is built so that the two cannot be confused, even by a bad day.

## 1. The dream has no booking tool

The overnight cycle is a local pipeline that reads the agent's own past session transcripts and rewrites *skill files*. Its entire tool surface is a terminal pointed at that pipeline, whose only output is candidate markdown written to a timestamped output directory.

There is no calendar tool, no booking integration, no messaging tool in scope. The process does not "decide not to" book an appointment — it has no mechanism by which booking is expressible. Dreams are about prose, not about anyone's week.

## 2. Three gates between an artifact and reality

**Gate 1 — Human-gated deploy.** Nothing lands in the live skill tree automatically. Candidates sit in an output directory for diff review; every deploy is a deliberate copy after that review.

**Gate 2 — Structural vetoes, not vibes.** Hard deterministic constraints run before any scoring gets a vote: maximum size, required structure, and content-preservation floors (code-fence count must not decrease, directive lines must not drop below a floor). A candidate that eats a skill is blocked mechanically — it is not a judgment call, and it cannot be argued with by a better score elsewhere.

**Gate 3 — Acting on the world is separately gated.** Side-effecting tools — shell commands, file writes, service management, outbound messages — sit behind per-tool approval policies, and auto-approve is **session-scoped**: it does not persist into a background, scheduled, or overnight run. Scheduled jobs are additionally designed on the assumption that *nobody can answer a question inside them*, so state-changing work is deliberately excluded from them; they are watchers that report, and the mutation is a prompt back to a human.

## 3. The honest part: wrong is cheap

No system that can act offers a 100% guarantee. The design goal is therefore not "never wrong" but **"wrong is cheap."** Every state-changing action is chosen to be trivially reversible: a calendar entry is cancellable, a deploy is a git-visible file copy, a firewall rule is one line. The default posture for anything that mutates real state is **dry-run → apply → verify**.

Guardrails first, approval second, reversibility as the backstop. That ordering is the whole design.
