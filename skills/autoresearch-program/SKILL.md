---
name: autoresearch-program
description: Generates `program.md` at the repo root from the autoresearch program template — the operating directive a fresh agent session follows to run an autonomous experiment loop, with scope, verifier commands, a noise-aware acceptance rule and stop conditions filled in. Run after autoresearch-verify has built and tested the verifier script. Use when a user wants to generate or regenerate the loop directive for an autoresearch run, or is ready to start an autoresearch loop.
---

# Autoresearch Program

Fill in the loop directive (`program.md`) for an autoresearch run and write it to the repo root. The human then hands `program.md` to a fresh agent session, and the loop runs from there without these skills.

The template is written for current models: plain rules, each with its reason, and explicit stop conditions. Do not add capitals, repeated warnings or "never stop" language when filling it in. Current models follow instructions closely, and emphasis written for older models makes them apply a rule more rigidly than intended.

## Prerequisites

- `autoresearch-verify` has built the verifier and its tests passed. Read the verifier before continuing: the mutable globs, default branch, results log path, persistence path and `NOISE_MARGIN` come from it.
- The verifier is committed on the default branch. Its scope check diffs against that branch, so an uncommitted verifier would count as a scope violation.
- The working tree is clean.

## What this skill produces

- `<repo root>/program.md`, from `./program.template.md`.
- A `.gitignore` entry for the notes file. `autoresearch-verify` has already ignored the results log and the persistence directory; add them if they are missing.

The skill does not start the loop, create branches or change the verifier.

## Values to settle

Take what the verifier already fixes from the verifier. Ask the human for the rest, one question at a time.

| Placeholder | Value |
| --- | --- |
| `{{VERIFY_CMD}}` | The verifier command without a mode. Default `python verify.py`. |
| `{{MUTABLE_SCOPE}}` | The verifier's mutable globs, as Markdown bullets. |
| `{{IMMUTABLE_SCOPE}}` | Bullets naming what matters most among the immutable paths: the verifier and its persistence directory, tests, benchmarks, fixtures, datasets, the held-out set, lockfiles, CI files, and `program.md`. |
| `{{DEFAULT_BRANCH}}` | The verifier's default branch. |
| `{{BRANCH_PREFIX}}` | Default `autoresearch`. Each run creates `<prefix>/<tag>`. |
| `{{RESULTS_LOG}}` | The verifier's results log path. |
| `{{NOTES_FILE}}` | Default `autoresearch-notes.md` at the repo root. |
| `{{ACCEPTANCE_RULE}}` | See below. |
| `{{EXPERIMENT_CAP}}` | The number of candidates the human will pay for. Give them the cost of one candidate (light budget, plus heavy when it runs) so they can choose. No default. |
| `{{STAGNATION_WINDOW}}` | Discards in a row before the loop changes direction. Default `6`. |
| `{{STAGNATION_LIMIT}}` | Discards in a row before the loop stops. Default twice the window, `12`. |

### Acceptance rule

Write the rule as prose addressed to the loop agent, with the measured margin as a number. Default, for a metric that is minimized with a margin of 0.004:

> Keep the candidate when `valid` is true and `score` is lower than the current best score by more than 0.004. The current best is the score of the last kept candidate in the results log. 0.004 is the measured run-to-run noise of the verifier, so a smaller difference is not evidence of an improvement. One exception: a candidate that clearly simplifies the code may be kept when its score is within 0.004 of the current best in either direction.

If the margin is zero, the rule is "strictly better" and the exception becomes "equal score". If the human wants a stricter rule for a noisy metric, such as winning two runs in a row, write that instead. The heavy check is part of the loop itself and does not belong in this rule.

## Steps

1. **Read `./program.template.md`.**
2. **Substitute every placeholder** from the table. Change nothing else in the template. If a section looks wrong for this repo, raise it with the human instead of rewriting it; the sections depend on each other, and on the verifier's interface.
3. **Write `<repo root>/program.md`.** If one exists, show the human the diff and get confirmation before overwriting. Check that no `{{` remains.
4. **Update `.gitignore`** with the notes file, and with the results log and the persistence directory if they are missing. These files must be ignored because the verifier's scope check counts untracked files as changes. Do not ignore the verifier or `program.md`.
5. **Hand off.** Tell the human:
   - Where `program.md` is, the mutable scope, the acceptance rule and the stop conditions, in a few lines.
   - To commit `program.md` and the `.gitignore` change on the default branch before starting.
   - To record the held-out baseline first if they have not: `<verifier command> --mode blind` on the default branch.
   - To start a fresh agent session for the loop, preferably in a dedicated worktree (`git worktree add ../<repo>-autoresearch <default branch>`), at a high reasoning-effort setting, with permissions that let it run the verifier and git without prompting. Suggested first message:

     > Read `program.md` and follow it. Do the setup with me, then run the loop on your own until a stop condition in the file is met.

   - After the run: read the final report, then run `<verifier command> --mode blind` on the run branch and compare with the held-out baseline. A gain in the loop that does not appear on held-out data is overfitting to the loop's metric, not an improvement.

## Boundaries

- Substitution only. The template's rules are the method.
- Do not start the loop. It runs from a fresh session so that it begins with a clean context.
- Do not edit the verifier. If it is wrong, return to `autoresearch-verify`.
