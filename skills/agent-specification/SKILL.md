---
name: agent-specification
description: Write or review the specification of an agent, or of a system of several agents, through a question/answer session. Chooses the arrangement first (one agent, pipeline, orchestrator or blackboard), then settles one SPECIFICATION.md per agent and, when there is more than one agent, a SYSTEM.md that states how they are joined. Works in a fresh repo or against one role of a system that already exists. Takes an optional path to a specification or system document to review. Use when defining, scoping or reviewing an agent or a multi-agent system, choosing between agent patterns, writing an agent's SPECIFICATION.md, or giving each role of an existing agent system a written scope.
argument-hint: "[<path-to-specification-or-system.md>]"
---

# Agent specification

Settle what an agent is before any of it is built: its one job, what it will not do, and the limits that hold when nobody is watching. When the work needs several agents, settle how they are arranged and joined as well.

This skill writes documents. It does not scaffold, and it writes no code except the one test described in phase 5, and that only on a yes.

## What it produces

- **`SPECIFICATION.md`, one per agent.** A plain markdown document with eleven sections. It is the agent's scope for the people who own it, and it is written to be loaded as the agent's instructions: plain statements of the situation, addressed to the agent where it gives direction.
- **`SYSTEM.md`, only when there is more than one agent.** It names the arrangement, lists the agents, and states every handoff between them and the limits on the system as a whole.

Propose where each document goes and confirm it before writing:

| Situation | Default paths |
| --- | --- |
| One agent, fresh repo | `SPECIFICATION.md` in the repo root |
| Several agents | `SYSTEM.md` in the repo root, `agents/<name>/SPECIFICATION.md` for each |
| A role in a system that already exists | wherever that repo keeps its role prompts or design documents; ask |

Never overwrite an existing document unasked. If one is already at the path, say so and ask whether to review it or start again.

## How it is invoked

- **With no argument.** Run the session from the start: the job, the arrangement, then each document.
- **With a path to a specification.** Review that one agent: fill missing sections by asking, then evaluate it as in phase 4.
- **With a path to a system document.** Review it and every specification it names.

If the path does not exist or is not one of these documents, say so and stop. Do not fall back to the session without asking.

When the repo already holds the agents' code, read it before asking anything. The roles, their tools, their triggers and their limits are facts, and the user should be confirming what you found, not reciting it.

## How the session runs

- Ask one question at a time and wait for the answer.
- Propose a concrete answer whenever you can infer one, so the user is confirming or correcting instead of writing from scratch.
- Look facts up yourself. Decisions are the user's: put each one to them.
- When an answer breaks a constraint, say so then and settle it before moving on, so the evaluation at the end holds no surprises.
- Show each full document, in the user's words, and write it only when they confirm it.

The content is the user's statement of intent. This skill questions it and helps word it; it does not decide it.

## Phase 1: choose the arrangement

Start by asking for the job in one sentence. Then work down this list and stop at the first yes:

1. **Can one agent with good tools do it?** Then it is one agent. Skip to phase 3.
2. **Could the steps be written as a checklist before starting?** Pipeline.
3. **Are the kinds of help known, but the details depend on the request?** Orchestrator.
4. **Does the next step depend on what is discovered?** Blackboard, with strict limits.

Read [PATTERNS.md](PATTERNS.md) before proposing an answer. It says what each arrangement is, what its documents must state, and how it fails.

One agent is the default, and the user has to argue their way out of it. Splitting earns its cost only when parts need very different instructions or tools, when parts can run at the same time, or when each part should be tested on its own. Hold to one agent when speed and cost matter more than structure, and above all when the user cannot yet say what each agent would own. Ask for that list of owners before accepting a split; if it cannot be written, the answer is one agent.

When two arrangements seem to apply, one contains the other. Describe the outer one in `SYSTEM.md` and treat the inner group as a single agent within it, with a system document of its own.

Record the choice, and the reason the next simpler arrangement was not enough, in the system document's Arrangement section. That reason is what a later reader needs when the system has grown special cases and someone asks whether it is still the right shape.

## Phase 2: the system document

Skip this phase for one agent.

`SYSTEM.md` has one `##` section for each of these:

| Section | What to get | The constraint |
| --- | --- | --- |
| Name | short name of the system | lowercase letters, digits and dashes |
| Job | what the system does for whoever asks | one sentence |
| Non-goals | what the system as a whole will not do | at least two |
| Arrangement | pipeline, orchestrator or blackboard | exactly one, with the reason the simpler one was not enough |
| Agents | every agent, with its job and what it alone owns | no two agents own the same thing; every agent owns something; no agent's job can succeed only by undoing another's |
| Handoffs | every place work passes from one agent to another | each has a sender, a receiver, what is passed, and the check plain code makes on it before the receiver sees it: its form, how old it may be, and whether it makes sense |
| Shared state | anything more than one agent reads, writes or calls: a board, a queue, an API | for each item, who may write it, what a valid write looks like, and how often one agent may touch it; "none" is an answer |
| Limits | what bounds one request across all agents | a hop limit, one budget tracked in one place and sized on the hardest real requests, and the fallback answer given when either runs out: short and safe, not half-finished work |
| Escalation | when the system stops and asks a person | concrete conditions, including what happens at the hop limit |
| Log | what is recorded | every message between agents, with enough to replay a failed request |

A request is one unit of work entering the system: one item in the queue, one tick of the timer, one question from a person. A hop is one handoff.

Each arrangement adds requirements to Agents, Handoffs and Shared state. They are listed in [PATTERNS.md](PATTERNS.md); ask for them in this phase.

The checks on handoffs, the limits, the caps on shared state and the log are guardrails, and a guardrail is plain code outside the agents. For each one, ask where that code will live. "The agent will check it" is not an answer, because the agent is the thing being checked.

## Phase 3: each agent's specification

One document per agent, each with one `##` section for each of these:

| Section | What to get | The constraint |
| --- | --- | --- |
| Name | short name | lowercase letters, digits and dashes; one agent, one name |
| Job | what it does, ongoing | one sentence, one verb, no "and" |
| Non-goals | what it will not do | at least two, drawn from things the user might later be tempted to add |
| Trigger | what starts it | exactly one |
| Workspace | where it works | one directory or repo; its tools touch nothing outside it |
| Output | what it produces | exactly one |
| Tools | what it may call | at most 6, each with a one-line purpose; no general shell tool |
| Done check | how one run's success is decided | a shell command whose exit code answers it; not a judgment |
| Budget | limit per run | tokens, wall time and steps, all three |
| Memory | what carries between runs | at least one named document, each with a one-line purpose and a rule for what gets dropped |
| Escalation | when it stops and asks | concrete conditions |

Ask what a run with nothing to do looks like. The right answer is nearly always "exit quickly and cheaply"; an agent that invents work when idle is the most common way these go wrong.

### An agent inside a system

Several sections are no longer free choices. Derive them from the system document and have the user confirm them:

- **Trigger** is the handoff the agent receives. The first agent's trigger is whatever starts a request. A trigger that is a timer states its interval.
- **Workspace** is the agent's alone to write. Its tools cannot change another agent's files, instructions or process. Whatever two agents both touch is shared state and is named in the system document.
- **Output** is the handoff the agent makes, in the form its check expects.
- **Non-goals** include the jobs of its neighbours, by name. Each agent's first temptation is to do the next agent's work.
- **Budget** fits under the system's limit: the per-run budgets, multiplied through the hop limit, must not exceed it.
- **Escalation** includes what the agent does when it receives work that has reached the hop limit, or work that failed its check. It also includes finding its own work undone or changed by another agent: the agent stops and asks a person, and does not put the work back.
- **Memory** is what this agent alone carries. Anything a second agent reads is shared state and belongs in the system document.

Write each specification so it stands alone. The agent is given its own document, not the system's, so what it needs to know about its neighbours has to be said in its own sections.

### A role in a system that already exists

The host system usually fixes some of what a specification would otherwise decide: the daemon starts the role, the workspace is the system's, the budget is shared. Keep all eleven sections and record those as facts, naming where the system sets them ("Started by the scheduler when a new item is queued; see `src/scheduler.ts`"). A section left out reads as a boundary nobody thought about.

Where the code allows more than the constraint does, such as nine tools or no done check, do not shrink the specification to match the table or the table to match the code. Record what the code does, state it as a departure with its reason, and ask whether the user wants it kept or changed.

### An agent to be built on pi-durable-template

If the user means to build the agent on [pi-durable-template](https://github.com/will-wright-eng/pi-durable-template), fetch the template first. Its `src/definition.ts` holds the section headings its `check` command requires and the forms its values take, and `docs/SPECIFICATION.example.md` shows the tone. Where they differ from the table above, follow the template and tell the user what differed.

The template accepts fewer answers than the table does, and the specification should give them in those forms:

- Trigger: a timer with an interval, a file drop at a path, or the task queue.
- Output: a file at a path, a commit on a branch, or a draft PR on a branch.
- Two tools, `remember` and `escalate`, are built in. They do not count toward the 6 and their names cannot be reused. `remember` replaces a memory document with its full new text, so a document shrinks only if the specification tells the agent what to leave out.

The template builds one agent and knows nothing of a system. [PATTERNS.md](PATTERNS.md) says what joining several of them takes.

## Phase 4: evaluate

Judge every document against its constraints. The common failures are about scope, and only reading finds them.

For each agent:

- **Two jobs in one.** The job sentence contains "and", or the tools serve two unrelated purposes. Propose a split and ask which to keep.
- **A one-off dressed as an agent.** If the job finishes once and never recurs, it is a script. Say so.
- **A done check that needs judgment.** "The code is good" is not checkable. Push for a command: tests pass, a file exists, a diff is non-empty.
- **Tool sprawl.** More than 6 tools, a tool with no link to the job, or a tool that amounts to a shell. Ask what breaks without it.
- **Missing non-goals.** Their absence usually means the boundary has not been thought about.
- **Memory that is really transcript.** "Remember everything it did" is not a memory document. Ask what the next run must know to avoid repeating work or repeating a mistake.
- **Memory that only grows.** Each document needs a rule for what gets dropped or summarized.
- **No budget, or a budget on one dimension only.**
- **Vague escalation.** "When stuck" is not a condition. "After two failed done checks on the same task" is.
- **An instruction standing in for data.** A section tells the agent to be careful about a fact, or to admit not having it, when the agent has no means of finding it out. The instruction does not supply the fact and can make the answers worse. Ask where the fact comes from: the handoff or a tool.
- **Prose the agent cannot act on.** A section that only makes sense to someone who sat in the design conversation needs rewriting until it stands on its own.

For a system, also:

- **A split nobody can justify.** An agent that owns nothing, or two that own the same thing. Propose merging them.
- **The wrong arrangement.** The documents describe one arrangement and behave like another; [PATTERNS.md](PATTERNS.md) lists the sign for each.
- **An unchecked handoff.** One agent's output reaches the next as fact with no code in between. Bad data spreads this way.
- **A checker nobody checks.** Where the check on a handoff is itself a model, ask how its verdicts are sampled and read by a person. A checker on the same model as the agent it checks tends to share that agent's blind spots, so its agreement is weak evidence.
- **Agreement counted as evidence.** A request that finishes when the agents agree, or by a vote among them. Agents on the same model make the same mistakes, and a group of them settles on what all of them already knew. Ask for a test that code can run.
- **Jobs that cannot both succeed.** Two agents whose jobs pull the same thing in different directions will each undo the other's work. Settle which job stands before either agent is built.
- **An agent that can reach another.** Tools or a workspace that let one agent change another's files, instructions or process. Ask what keeps it out, in code.
- **A shared resource with no rate cap.** A queue, an API or a board that several agents may touch as often as they like. Agents that are each behaving sensibly will still flood it.
- **Copies left to divide the work.** Several copies of one agent running at once, each choosing its own slice of the work, branch name or output path. They will choose the same ones. Code assigns them.
- **No hop limit**, or one with nothing said about what happens when it is reached.
- **Budgets that do not add up.** Per-agent budgets with no system limit, or a system limit tracked in more than one place.
- **No fallback answer.** When the limit runs out mid-request, the system needs something decided in advance to say.
- **No log of messages between agents.** Without it a failed request cannot be replayed.
- **Limits that live only in prose.** A limit with no named place in code is a request, and nobody is watching to see it honoured.

Report findings as a short list: what passes, what fails and why, and a proposed fix for each failure. Edit a document only after the user agrees.

A departure from a constraint is allowed when the user wants it. State it and its reason in the section it belongs to, so it is visible later. One or two are fine. A document that needs many is probably describing the wrong arrangement, and it is more useful to say so.

## Phase 5: tie the documents to the code

Only when the agents' code already exists.

For every limit a document states (tools, budget, trigger, hop limit, who may write shared state and how often, where each agent may write), find where the code enforces it and list the pairs for the user. Three outcomes are worth reporting:

- the code enforces what the document says;
- the code enforces something different, which is a finding to settle one way or the other;
- nothing in the code enforces it.

Then offer a test that fails when a document and the code disagree: it reads the specification's tool list and budget and compares them with the values the role is registered with. Without that test the two drift apart within weeks and the document becomes a description of an earlier system. Write it only on a yes, in the repo's own test style.

## Handing over

Tell the user, briefly:

- the arrangement chosen and why the simpler one was not enough
- each document written and where
- every departure recorded
- what the evaluation found and how each finding was settled
- which stated limits no code enforces yet

A specification written for pi-durable-template is built by the `new-pi-durable-agent` skill, one agent per run of that skill, in a fresh repo. That skill reads `SPECIFICATION.md` only; `SYSTEM.md` stays with the people who own the system.

## References

- [PATTERNS.md](PATTERNS.md): the four arrangements in detail
- [Building a Multi-Agent System: 3 Patterns, Explained Simply](https://kadhar.dev/blog/multi-agent-systems-from-scratch): the source of the arrangements, the decision sequence and the guardrails
- [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems): the source of the limits on shared resources, on one agent's reach into another, and on treating agreement between agents as evidence
- [pi-durable-template](https://github.com/will-wright-eng/pi-durable-template): the single-agent scaffold a specification can be built on
