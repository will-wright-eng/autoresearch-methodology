---
name: new-pi-durable-agent
description: Bootstrap an always-on, long-running agent from will-wright-eng/pi-durable-template. Takes a path to a specification markdown file, or no argument to define the specification through a question/answer session. Use when starting a pi-durable agent, writing or reviewing an agent's SPECIFICATION.md, or scaffolding a tightly scoped backend agent in a fresh repo.
argument-hint: "[<path-to-specification.md>]"
---

# New pi-durable agent

Turn a fresh repo into a running, tightly scoped, always-on agent built on pi-durable-template.

The work has three phases, in this order: settle the specification, pull in the template, shape the template to the specification. Do not scaffold before the specification is settled. The specification is where scope gets decided, and scope that is still loose when code exists tends to stay loose.

## How it is invoked

- **With a path to a specification file.** The user has already written the document. Read it, evaluate it, and build from it.
- **With no argument.** Run a question/answer session in which the user defines the specification, then write it.

Either way the result of phase 1 is a settled `SPECIFICATION.md` in the root of the repo being built, which is the current directory. A file given by path that lives elsewhere or has another name is copied there; the original is left alone.

If there is no argument but the repo root already holds a `SPECIFICATION.md`, say so and ask whether to build from it or start a new one. Do not overwrite it unasked.

## What "always on" means here

These agents are not run once and discarded. Each one is installed as a service and keeps working indefinitely: it wakes on its trigger, reads what it remembered, does a bounded piece of work, writes down what the next wake needs, and exits. From the owner's point of view it is always there.

Two consequences shape everything below:

- **No single run matters much; the sequence does.** The agent must survive being killed at any moment and must get better informed over time. That is why memory documents and the run journal are first-class, and the transcript is disposable.
- **Nobody is watching.** Limits have to be enforced by the scaffold in code, and the conditions for stopping and asking a human have to be concrete, because there is no one to notice a slow drift.

## What the specification is

`SPECIFICATION.md` is a plain markdown document that defines the agent. The user defines it; this skill helps them write it and questions it, but its content is their decision.

It does two jobs at once:

- It is the scope of the agent, for the humans who own it.
- It is loaded as the agent's instructions on every wake. Write it to be read by the agent: plain statements of the situation, addressed to it where it gives direction.

There is no separate configuration file and no hand-written prompt. The limits the document states (tools, budget, trigger, output, done check, memory documents) are repeated as values in `src/agent.ts`, which is where the scaffold enforces them. The two must agree, and are always changed together.

On each wake the scaffold adds a short briefing after the specification: the wake number, the current text of every memory document, the tasks for this wake, the one output and the done check. The specification does not need to repeat those mechanics.

## What this skill assumes

- Template repo: `https://github.com/will-wright-eng/pi-durable-template`
- Fixed stack, inherited from the template and not up for discussion here: pi-durable (TypeScript, run with Bun), Cloudflare AI Gateway as the model provider, SQLite storage, launchd on macOS or systemd on Linux, POSIX-only agent code.
- The template is the source of truth. `docs/SPECIFICATION.example.md` shows the sections and the tone, `src/definition.ts` holds the types and limits the scaffold enforces, `README.md` and `AGENTS.md` explain the layout and the design decisions, and `make help` lists the commands. Where this skill and the template disagree, follow the template and tell the user what differed.

The template does not ship a `SPECIFICATION.md` of its own. The one in the repo root is always this agent's.

If the template repo cannot be reached, or has no `docs/SPECIFICATION.example.md`, `src/agent.ts` or `Makefile`, stop and tell the user what is missing. Do not reconstruct the template from this skill's description; a guessed scaffold would look right and behave differently.

If the user asks to change the fixed stack (another model provider, Postgres, a browser, a remote sandbox), say that this is outside what the template supports and ask whether they want to proceed anyway as a deliberate departure. Do not quietly accommodate it.

## Phase 1: the specification

Fetch the template's `docs/SPECIFICATION.example.md` first, in both modes, so the questions and the evaluation match the sections the scaffold expects.

The document has one `##` section for each of these, with exactly these headings, and the template's `check` command fails if any is missing:

| Section | What to get | The constraint |
| --- | --- | --- |
| Name | short name | lowercase letters, digits and dashes; one agent, one name |
| Job | what it does, ongoing | one sentence, one verb, no "and" |
| Non-goals | what it will not do | at least two, drawn from things the user might later be tempted to add |
| Trigger | what wakes it, and how often | exactly one: a timer with an interval, a file drop at a path, or the task queue |
| Workspace | where it works | one directory or repo; tools cannot touch anything outside it |
| Output | what it produces | exactly one: a file at a path, a commit on a branch, or a draft PR on a branch |
| Tools | what it may call | a list of at most 6, each with a one-line purpose; no general shell tool |
| Done check | how one wake's success is decided | a shell command, run in the workspace, whose exit code answers it; not a judgment |
| Budget | limit per wake | tokens, wall time and steps, all three |
| Memory | what carries between wakes | at least one named document, each with a one-line purpose and a rule for what gets dropped |
| Escalation | when it stops and asks | concrete conditions |

Two tools, `remember` and `escalate`, are built in. They do not count toward the 6 and those names cannot be reused. `remember` replaces a memory document with its full new text, so a document shrinks only if the specification tells the agent what to leave out.

### No argument: the question/answer session

Start by asking the user for the job in one sentence, and work outward from there through every section in the table.

Ask one question at a time and wait for the answer. Propose a concrete answer whenever you can infer one, so the user is confirming or correcting instead of writing from scratch. When an answer breaks a constraint, say so then and settle it before moving on, so the evaluation at the end holds no surprises.

Because the agent is always on, also ask what a wake with nothing to do looks like. The right answer is nearly always "exit quickly and cheaply"; an agent that invents work when idle is the most common way these go wrong.

When every section is answered, show the user the full document, in their words, and write `SPECIFICATION.md` only when they confirm it. Then evaluate it as below.

### With a path: read it

Read the file. If it does not exist or is not a specification, say so and stop; do not fall back to the interview without asking. If sections are missing, ask for each one, one question at a time, as in the session above. Then evaluate.

### Evaluate

Judge the document against the constraints in the table. The template's `check` command only confirms that the sections exist; the common failures are about scope, and only reading finds them.

Look for these in particular:

- **Two jobs in one.** The job sentence contains "and", or the tools serve two unrelated purposes. Propose a split into two agents and ask which one to build now.
- **A one-off dressed as an always-on agent.** If the job finishes once and never recurs, it is a script, not a long-running agent. Say so.
- **A done check that needs judgment.** "The code is good" is not checkable. Push for a command: tests pass, a file exists, a diff is non-empty.
- **Tool sprawl.** More than 6 tools, a tool with no link to the job, or a tool that amounts to a shell. Ask what breaks without it.
- **Missing non-goals.** Their absence usually means the boundary has not been thought about.
- **Memory that is really transcript.** "Remember everything it did" is not a memory document. Ask what the next wake must know to avoid repeating work or repeating a mistake.
- **Memory that only grows.** A document added to on every wake, forever, will eventually crowd out the work. Each document needs a rule for what gets dropped or summarized.
- **No budget, or a budget on one dimension only.** A continuously running agent without a cap fails expensively.
- **Vague escalation.** "When stuck" is not a condition. "After two failed done checks on the same task" is.
- **Prose the agent cannot act on.** The document is the agent's instructions. A section that only makes sense to someone who sat in the design conversation needs rewriting until it stands on its own.

Report findings as a short list: what passes, what fails and why, and a proposed fix for each failure. Edit the document only after the user agrees, since it is their statement of intent.

### The gate

Proceed to phase 2 only when every section is present and every constraint holds. If the user wants to depart from a constraint, state the departure and its reason in the relevant section of `SPECIFICATION.md`, so it is visible later. One or two are fine. If a specification needs many, it is probably the wrong shape for this template, and it is more useful to say so than to scaffold it.

Some limits cannot be departed from without changing the scaffold, because `check` rejects them: more than 6 tools, a missing section, an empty done check, no memory document. Say that plainly if the user asks for one.

## Phase 2: pull in the template

The repo is expected to be fresh. Check first: if it contains files other than the specification, git metadata, a README or a license, list them and ask before continuing, because copying a template over existing work can destroy it.

Copy the template's contents into the repo without its git history, so the new agent has its own history. The template has no `SPECIFICATION.md`, so the user's is untouched; leave `docs/SPECIFICATION.example.md` in place as the format reference. If the repo already had a README or a license, keep the user's.

Read the template's `README.md` and `AGENTS.md` before changing anything, then set the repo up with the Makefile:

1. `make env` creates `.agent/` and `.agent/env` from `.env.example`. `.agent/` holds every artifact of the running agent (env file, database, inbox, lock, logs, backups) and is gitignored.
2. Set `AGENT_WORKSPACE` in `.agent/env` to the absolute path of the workspace the specification names. Ask the user for the path if the document does not give one.
3. `make setup` installs dependencies and runs `check`. It reports the example agent at this point; that is expected until phase 3.

Use the Makefile targets and CLI commands as the template names them; `make help` lists them.

## Phase 3: shape it to the specification

The template ships with one example agent, a changelog drafter, and everything specific to it lives in `src/agent.ts`. The rest of `src/` (the wake cycle, budget enforcement, guard, inbox, memory, storage, service generation and CLI) is the fixed runtime and should stay identical across agents; that sameness is what makes agents cheap to create and easy to compare.

Change only:

1. **`src/agent.ts`.** Replace the example definition with one that states the specification's values: name, trigger, output, tools, done check, budget and memory document names, in the shape `AgentDefinition` in `src/definition.ts` requires. Every value must match the document. If you need a value the document does not give, that is a gap in the specification: ask the user and update the document first.
2. **Tools.** Register exactly the tools the specification lists. Use pi-durable's built-in `read`, `write` and `edit` where they fit. Implement any other tool small, with a test, and confirm the pi-durable API against the installed package's README and types, as `AGENTS.md` directs. A tool that takes a file path must take it in an argument named `path`, because that is the argument the guard checks against the workspace. Do not add a tool that runs arbitrary shell commands.
3. **The idle path.** Give the agent a standing task only if the specification says it has work to do on every wake. Without one, a wake with an empty inbox ends as idle, which is the cheap exit most agents want.
4. **The dry-run script.** Rewrite the scripted model responses in `src/agent.ts` so a dry run walks through this agent's tools, in the order a normal wake would use them, and ends by calling `remember`.
5. **Tests.** Update the tests that depend on the example agent's file names or tools. Leave the tests of the runtime alone.
6. **Environment.** Add to `.env.example` and `.agent/env` only the variables this agent's own tools need. Never write real secrets into a tracked file; tell the user which values to supply in `.agent/env`.
7. **README.** Replace the template's description with a short one of this agent, keep the commands that still apply, and record the template commit you copied from, so later template fixes can be compared against a known starting point.

Do not write a separate system prompt. If the agent needs to be told something, it belongs in `SPECIFICATION.md`, and the user agrees to the wording.

Keep agent code POSIX-only. macOS specifics belong in the service generator and nowhere else.

## Verify before handing over

- `make check` passes: the definition is valid, the specification has every section, and `.agent/` and the environment are in place. It prints a note, not a problem, while the Cloudflare values are unset.
- `make lint`, `make typecheck` and `make test` pass; the template's CI runs the same three on the new repo. The tests include the kill test: a wake killed mid-run is finished by the next one without redoing committed work.
- `make dry-run` completes with outcome `done`. It scripts the model, stubs the tools, skips the done check and stores nothing, so it shows the wake cycle works and nothing more.
- Read `SPECIFICATION.md` and `src/agent.ts` side by side one last time and confirm each stated limit matches.
- If the user has filled in the Cloudflare values in `.agent/env`, offer one real wake with `make wake`, then show `make journal` and `make memory`. A second real wake that starts from what the first one remembered is the evidence that the agent is long-running in more than name. Each real wake costs money, so ask before running them.

The agent is not always on until its service is installed, so end by offering to install it. Do not install it without a yes: it starts something that runs unattended on the user's machine and spends money on each wake. Show the service files first with `make service`. After `make install`, show `make status` for checking on it, `make journal` for reading what it did and `make uninstall` for removing it.

## Final report

Tell the user, briefly:

- the specification as built, including any stated departures from the constraints
- what you changed from the template and what you left untouched
- which checks ran and their results, and which did not run and why
- whether the service is installed, and the exact commands to run one wake, submit a task, install and uninstall
- anything where the template did not match this skill's expectations
