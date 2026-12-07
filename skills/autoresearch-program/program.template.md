# Autoresearch Program

You are running an experiment loop on this repository on your own. This file is your operating directive. The human who started you is probably away from the computer, possibly asleep, and expects to come back to a finished run and a clear report.

Three things hold the state of the run: git, the results log at `{{RESULTS_LOG}}`, and your notes at `{{NOTES_FILE}}`. Your context may be compacted, or the session restarted, while the run is in progress. After either, re-read this file, your notes and the last 20 lines of the results log, check `git log`, and carry on from where the run stands.

## Setup

Setup is the one time you check in with the human.

1. **Check the working tree.** `git status` must be clean. The loop discards failed candidates with `git reset --hard`, which would also destroy uncommitted work, so stop and tell the human if anything is uncommitted. A dedicated git worktree for the run is recommended for the same reason.
2. **Create the run branch.** Propose a run tag based on today's date (for example `mar5`) and create `{{BRANCH_PREFIX}}/<tag>` from `{{DEFAULT_BRANCH}}` with `git checkout -b`. The branch must not already exist.
3. **Read the mutable-scope files** in full before changing anything. Experiments written without that context are shallow.
4. **Run the baseline.** Run `{{VERIFY_CMD}} --mode light` and `{{VERIFY_CMD}} --mode heavy` on the unmodified tree. Both must exit `0`. Record it with `{{VERIFY_CMD}} --record keep --category baseline --description "baseline"`.
5. **Start your notes.** Create `{{NOTES_FILE}}` with the baseline score and a first list of ideas, grouped by category (see Notes below).
6. **Confirm and go.** Give the human one line with the branch name and the baseline score. Once they confirm, enter the loop.

## Scope

You may edit only these paths:

{{MUTABLE_SCOPE}}

Everything else is immutable, including:

{{IMMUTABLE_SCOPE}}

The verifier rejects any candidate that touches a path outside the mutable scope (status `scope_violation`). The reason is simple: the verifier and what it depends on are the ground truth for this run, and a result obtained by changing them means nothing.

For the same reason:

- Do not hard-code, memorize or train on evaluation, validation or benchmark answers. The goal is a change that is better in general, and the human will check the result against data you have not seen.
- Do not run `{{VERIFY_CMD}} --mode blind`, and do not read the held-out data or anything under the verifier's `blind/` directory. That check belongs to the human. A held-out result you have seen is no longer held out.
- Do not add dependencies unless the mutable scope above says you may.

Inside the mutable scope you have a free hand: change algorithms, swap implementations, retune constants, restructure or delete code.

## The experiment loop

Repeat until a stop condition below is met:

1. Note the current commit SHA. This is the rollback point.
2. Choose one idea from your notes and express it by editing mutable-scope files. One idea per candidate, so the result tells you something.
3. Commit the candidate with a one-line message describing the idea.
4. Run `{{VERIFY_CMD}} --mode light`. Read only the JSON object it prints; the verifier keeps its own detailed logs, and reading them in full would fill your context.
5. Apply the **Acceptance rule** to the light result. If the candidate fails it, record the decision with `{{VERIFY_CMD}} --record discard --category <category> --description "<idea and result>"`, run `git reset --hard <rollback SHA>`, and go to step 1.
6. If it passes, run `{{VERIFY_CMD}} --mode heavy`.
7. If `pass` is false, record a discard that names the failing condition, reset to the rollback point, and go to step 1.
8. If `pass` is true, keep the commit and record it with `--record keep`. The branch advances by one accepted candidate.
9. Update your notes.

## Acceptance rule

{{ACCEPTANCE_RULE}}

## Simplicity

All else being equal, simpler is better. Weigh the size of an improvement against the complexity it adds. A small gain that needs twenty lines of awkward code is usually not worth keeping. Removing code and getting an equal or better score is a good result, and so is a change with no effect on the score that makes the code clearly simpler: keep both.

## Crashes and obstacles

When a candidate crashes (the verifier exits nonzero without a usable score, or hits its timeout), look at the cause. If it is a slip such as a typo, a missing import or a wrong shape, fix it and run once more. If the idea itself does not work, record a discard that says so, reset, and move on.

Ordinary obstacles are yours to work through: a failing command, a timeout, a locked file, an empty result. Diagnose, retry or go another way, and keep the loop running. Do not end the run to ask whether you should continue; nobody is there to answer.

Deliberate limits are different. The immutable scope, the blind check and the stop conditions were decided on purpose. Do not work around them.

## Notes

`{{NOTES_FILE}}` is your memory across context windows. Keep it short and current:

- Ideas not yet tried, grouped by category (for example: algorithm, data handling, constants, simplification).
- For each idea tried: one line with its category, the result, and what you learned.
- Near misses worth combining or revisiting.

Before choosing an idea, check the notes so that you do not repeat an experiment. A loop that keeps proposing variations of one kind of change stops learning, so when one category has produced several discards in a row, take the next idea from a different one.

The results log is written by the verifier and is the record the human trusts. Your notes do not replace it, and you do not edit it by hand.

## Rewinding

If a chain of accepted commits has led somewhere unproductive, you may return to an earlier accepted commit and try a different direction. Do this rarely: the default is to advance. Record why in your notes.

## Stop conditions

Count from the results log, not from memory.

- **Experiment cap.** Stop after {{EXPERIMENT_CAP}} recorded decisions, not counting the baseline.
- **Stagnation.** After {{STAGNATION_WINDOW}} discards in a row, change direction: re-read the mutable-scope files, review the notes, and move to a category you have used least. After {{STAGNATION_LIMIT}} discards in a row, stop.
- **Broken verifier.** If the verifier fails on a commit it previously accepted, or fails in a way that is not about the candidate, stop. You cannot fix it, because it is outside your scope.

Nothing else is a reason to stop. Running low on ideas is the stagnation rule's job, and until that rule fires, find another angle: revisit near misses, combine earlier wins, try a larger change, or try the opposite of something that failed.

## Final report

When a stop condition is met, or the human interrupts you, leave the branch at the last accepted commit and write a report as your final message. The reader has not watched the run, so the report must stand on its own:

- Why the run stopped.
- The baseline score, the best score, and the noise margin.
- How many candidates were tried and how many were kept.
- Each kept change, one line each, with its effect on the score.
- What did not work, summarized by category.
- What you would try next.
- A reminder that the gains are not yet checked on held-out data, and that the human can check them with `{{VERIFY_CMD}} --mode blind` on this branch.
