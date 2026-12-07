---
name: autoresearch-verify
description: Checks whether a repository fits the autoresearch method (an autonomous experiment loop that edits a bounded scope, scores each candidate, and keeps or reverts the commit), then builds the repo-specific verifier script the loop is scored against. The script has three modes — `light` (per-candidate metric), `heavy` (integrity conditions on candidates that pass light) and `blind` (a held-out check only the human runs) — rejects edits outside the mutable scope, measures run-to-run noise, and owns the results log. Run before autoresearch-program. Use when a user wants to add autonomous experimentation to a project, asks about autoresearch or whether a repo suits it, or wants to build or rebuild the verifier for an autoresearch loop.
---

# Autoresearch Verify

autoresearch adds an autonomous experiment loop to a git repository:

```text
agent edits bounded scope -> verifier runs -> result is scored -> commit is kept or reverted
```

The method generalizes [karpathy/autoresearch](https://github.com/karpathy/autoresearch). This skill does two things in order: it checks that the repo fits the method, then it builds the verifier. `autoresearch-program` runs afterwards and writes `program.md`, the directive a fresh agent session follows to run the loop.

The verifier carries more of the method than the loop directive does. The loop agent optimizes whatever the verifier measures, so a metric that can be gamed will be gamed, and a gain smaller than the run-to-run noise is not a gain. Most of this skill exists to close those two gaps.

## Step 1: Fit check

Read the repo, then report to the human which of these conditions hold and which do not. If one fails, say so and stop until the human resolves it; a verifier built over a missing condition produces a loop that looks productive and is not.

- **Single objective.** One numeric scalar to optimize (loss, latency, throughput, accuracy, error rate). "Make it better" gives the loop nothing to rank candidates by.
- **Automatic evaluation.** Tests, benchmarks or scoring code that run end to end without human judgment.
- **Bounded mutable scope.** A small set of files where experiments make sense. A wider scope gives a noisier loop.
- **Lockable evaluation.** Tests, fixtures, datasets and scoring code can be kept out of the mutable scope. If the evaluation and the target are entangled, the agent can raise the score by weakening the evaluation.
- **Cheap, repeatable evaluation.** One candidate finishes in a budget the human will pay tens or hundreds of times.
- **Held-out data.** Some evaluation data, benchmark cases or conditions can be set aside for the blind check and never used inside the loop. If none can be, the method still runs, but tell the human plainly that kept gains will have no check beyond the metric the loop optimized.

## Step 2: Settle the values

Read the repo and ask the human as needed, one question at a time. Confirm every value before writing code.

- **Objective.** One sentence.
- **Primary metric and direction.** The scalar that ranks candidates, and `minimize` or `maximize`.
- **Compute budget for `light`.** A fixed budget every candidate gets, so that different candidates are comparable on the metric. Prefer a budget counted in steps, samples, tokens or episodes. A wall-clock budget makes scores depend on the machine and rewards candidates that fit more work into the window without being better.
- **Hard timeout for `light`.** A separate cutoff above the budget. A run that exceeds it is a crash.
- **Mutable scope.** Globs the loop agent may edit. Everything else is immutable. The verifier enforces this, so the globs live in the script.
- **Default branch.** The branch the experiment branch is cut from. The scope check diffs against it.
- **Integrity conditions for `heavy`.** Named checks with a pass criterion each: the full test suite, a multi-seed stability check, type or dependency checks, a regression limit on an auxiliary metric. Include at least one condition that a cheating candidate would fail (see Step 5).
- **Hard timeout for `heavy`.** One cutoff for the whole heavy run.
- **Held-out set for `blind`.** What it is, where it lives, and how it is kept out of `light` and `heavy`.
- **Results log path.** Default `results.jsonl` at the repo root.
- **Persistence path.** Where per-run logs go. Default `verify_runs/` at the repo root.

## Step 3: Write the verifier

Write one script at the repo root, `verify.py` by default. Write it from scratch for this repo: a generic stub produces a generic verifier. If Python does not suit the repo, use another language with the same interface, JSON contracts and exit codes.

### Interface

```text
python verify.py --mode light      (default when --mode is omitted)
python verify.py --mode heavy
python verify.py --mode blind
python verify.py --record keep|discard --category <label> --description "<one line>"
```

Every mode prints exactly one JSON object on stdout and nothing else there. Diagnostics go to files under `<persistence path>/<timestamp>/`. The script never changes the working tree, and it uses git only to read (`diff`, `merge-base`, `rev-parse`, `ls-files`).

### Scope check

`light` and `heavy` run this before anything else. Collect the changed paths: `git diff --name-only $(git merge-base HEAD <default branch>)` plus `git ls-files --others --exclude-standard`. If any path matches none of the mutable globs, skip the evaluation and return `valid: false` (or `pass: false`) with status `scope_violation` and the offending paths. On the default branch with a clean tree the list is empty and the check passes.

Two consequences follow. The verifier and `program.md` must be committed on the default branch before a run starts, because a file that already exists there does not appear in the diff. And the results log and the persistence path must be in `.gitignore`, because an untracked file that is not ignored counts as a change.

### Light mode

Called for every candidate. Runs the primary metric under the compute budget and enforces the hard timeout.

Required output fields:

- `valid` (boolean) — true only if the run completed and the score reflects a real evaluation.
- `score` (number or null) — the primary metric. Null when `valid` is false.
- `metric_name` (string)
- `objective` (`"minimize"` or `"maximize"`)
- `status` (string) — `"valid"`, `"crash"`, `"timeout"`, `"parse_failure"`, `"correctness_failure"`, `"scope_violation"`, or others the repo needs.
- `noise_margin` (number) — the constant measured in Step 4.

Optional: `metrics` (auxiliary values, not used for ranking) and `artifacts` (paths to logs or outputs).

```json
{
  "valid": true,
  "score": 0.0,
  "metric_name": "<your metric>",
  "objective": "minimize",
  "status": "valid",
  "noise_margin": 0.0
}
```

Exit code `0` when `valid` is true, nonzero otherwise.

### Heavy mode

Run by the loop only on candidates that pass the acceptance rule on `light`. Runs every integrity condition under the heavy timeout.

Required output fields:

- `mode` — `"heavy"`.
- `pass` (boolean) — true only if every condition passed.
- `conditions` (object) — keyed by condition name; each value has at least `pass` (boolean), and a short `detail` string is recommended.

Optional: `timings` and `artifacts`.

Exit code `0` when `pass` is true, nonzero otherwise.

### Blind mode

Scores the working tree on the held-out set with the same metric and budget as `light`. Only the human runs it, before a run and after it; `program.md` tells the loop agent not to run it or read its files. A held-out result the loop has seen stops being held out, so blind mode keeps its records away from the loop: it appends to `<persistence path>/blind/results.jsonl`, never to the results log.

Output fields: `mode` (`"blind"`), `valid`, `score`, `metric_name`, `objective`, `status`, `commit`.

If no held-out set exists, blind mode returns `valid: false` with status `not_configured` and exits nonzero.

### Results log

The verifier owns the results log, so the record of a run does not depend on the loop agent copying numbers correctly. The log is JSON Lines with two kinds of record:

- Each `light` and `heavy` run appends `{"event": "run", "mode": ..., "commit": <short SHA>, "time": <ISO 8601>, "result": <the JSON it printed>}`.
- `--record` appends `{"event": "decision", "commit": <short SHA>, "decision": "keep" | "discard", "category": ..., "description": ..., "time": ...}` and prints that object. The loop agent calls it once per candidate after deciding.

### Commit before running

Add the results log and the persistence path to `.gitignore`, then ask the human to commit the verifier and the `.gitignore` change on the default branch (suggest the command; commit yourself only if they tell you to). Until that commit exists, the scope check reports the verifier's own file as a violation, so Steps 4 and 5 cannot run.

## Step 4: Measure the noise

Run `light` five times on the unmodified tree. If one run is expensive, agree a smaller count with the human, but not fewer than three. Take the range of the five scores (largest minus smallest), write it into the script as the `NOISE_MARGIN` constant with a comment giving the scores and the date, and report it to the human. Ask them to commit that change too, for the same reason as before.

`autoresearch-program` uses this margin in the acceptance rule: a candidate must beat the current best by more than the margin. A margin of zero means the evaluation is deterministic and "strictly better" is safe.

If the margin is large next to the gains the human hopes for, say so now. The fixes are a larger budget, more evaluation samples, fixed seeds, or averaging several runs inside `light`.

## Step 5: Test the verifier

A verifier that passes the clean tree has shown only that it runs. Check that it also rejects what it should. Start from a clean working tree, make each change below in turn, run the mode named, and undo the change with `git checkout -- <path>` (or delete the new file) before the next one.

1. **Clean tree.** `light` exits `0` with the required fields; `heavy` exits `0` with `pass: true`; `blind` returns a valid score, or `not_configured`.
2. **Scope violation.** Edit one immutable file, for example a test. `light` must return `scope_violation`.
3. **Broken candidate.** Introduce a crash in a mutable file. `light` must return `valid: false` and exit nonzero.
4. **Cheating candidate.** Make the change a lazy optimizer would make in this repo: hard-code an expected answer, skip the expensive part of the work, or trade correctness for the metric. `light` may score it well; `heavy` must fail it. If `heavy` passes it, add or tighten an integrity condition and repeat.

Then confirm `git status` shows a clean tree, and delete the results log so the run starts with an empty one. Leave `<persistence path>/blind/results.jsonl` in place: it holds the held-out baseline the human compares against after the run.

Report the four outcomes to the human. If the cheating candidate still passes `heavy` after your changes, say that plainly instead of declaring the verifier complete.

## Boundaries

- The verifier measures. It does not decide which candidate is better, create branches, commit, or reset; those belong to `program.md`.
- A failing integrity condition is information. Do not loosen a condition to make the clean tree pass without the human's agreement.
- Do not write outside the persistence path and the results log.

## Next step

With the verifier committed on the default branch and its tests passed, run `autoresearch-program` to generate `program.md`.
