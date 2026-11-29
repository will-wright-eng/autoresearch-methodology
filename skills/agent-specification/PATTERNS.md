# Arrangements

The four ways this skill arranges agents, simplest first. Each entry says when to choose it, what the documents must state, and how it fails. The arrangements and the guardrails follow [Building a Multi-Agent System: 3 Patterns, Explained Simply](https://kadhar.dev/blog/multi-agent-systems-from-scratch). The limits on shared resources, on one agent's reach into another, and on agreement between agents follow [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems).

Choose the first one that fits. Each step down the list buys flexibility and pays for it in testing: a pipeline can be tested stage by stage, and a blackboard can only really be tested whole.

| Arrangement | Who decides what happens next | Agents talk to | Choose when |
| --- | --- | --- | --- |
| One agent | the agent | nobody | one agent with good tools does the job |
| Pipeline | nobody; the order is fixed | the next stage only | the steps could be written as a checklist before starting |
| Orchestrator | the lead | the lead only | the kinds of help are known, the details depend on the request |
| Blackboard | each agent, from what is on the board | the board only | the next step depends on what is discovered |

## One agent

An agent is a model that can use tools and decides its own next step. One of them, with the right tools, is the answer more often than it looks.

**Documents.** One `SPECIFICATION.md`. No system document.

**Stay here when** the job fits in one sentence with one verb, the tools serve one purpose, speed and cost matter more than structure, or nobody can yet say what a second agent would own.

**Signs it has outgrown this.** The specification needs more than 6 tools that fall into unrelated groups, the instructions contradict themselves depending on which part of the job is under way, or two parts could plainly run at the same time.

## Pipeline

An assembly line. Each agent does one step and hands the result to the next, always in the same order. Each stage talks only to the one after it, and nothing goes back.

**The system document must state:**

- Agents: the stages, in order.
- Handoffs: one per adjacent pair, and no others. For each, the exact form of what is passed and the check made on it.
- Shared state: none. If two stages need the same information, the earlier one passes it on.
- Limits: the hop limit is the number of stages, and is stated anyway. Say what the system returns when a stage fails its check: nothing, or the last good result with a note.

**Each stage's specification takes:**

- Trigger: the previous stage's output arriving. The first stage's trigger starts the request.
- Output: the one thing the next stage's check accepts.
- Non-goals: the work of the stage before and the stage after, by name.
- Done check: the same test the handoff check makes, so a stage that passes its own check cannot fail the handoff.

**How it fails.** It is rigid. The first time a later stage needs to send work back, someone adds a special case, and after a few of those the system is an orchestrator or a blackboard that nobody designed. The sign to look for in the documents is any handoff that points backwards, or any stage whose escalation says "return to" an earlier one. When that appears, stop and choose again.

## Orchestrator

A lead agent with helpers beneath it. The lead reads the request, decides what help is needed, sends the work out and combines the answers. Helpers talk to the lead and never to each other.

**The system document must state:**

- Agents: one lead, and each helper with the one kind of help it gives.
- Handoffs: lead to each helper, and each helper back to the lead. None between helpers.
- The plan: the form the lead's plan takes, and the check plain code makes on it before any helper starts. At the least: every step names a helper that exists, and the number of steps is under a stated cap.
- Shared state: none between helpers. What a helper needs, the lead gives it in the handoff.
- Limits: how many helper calls one request may make, how many may run at once, and one budget for the whole request, held by the code that runs the lead.
- Copies: when the same kind of work goes to several copies of a helper at once, plain code gives each copy its slice of the work and the names it writes under (branch, path, id). Copies left to choose pick the same ones.

**The lead's specification takes:**

- Tools: sending work to a helper is a tool, one per helper or one that names the helper. They count toward the 6, which also caps the number of helpers at a size a lead can plan across.
- Non-goals: doing a helper's work itself.
- Output: the combined answer.
- Escalation: what it does when a helper fails, and after how many tries.

**Each helper's specification takes:**

- Trigger: a handoff from the lead.
- Output: one answer back to the lead, in the form its check expects.
- Non-goals: calling another helper, and answering the person directly.

**How it fails.** Everything flows through the lead, so a bad plan passes its mistake to every helper at once. That is why the plan is checked in code before it is acted on. The sign that the arrangement is wrong is helpers that need each other's results: the lead ends up relaying messages between them, which is a blackboard with a bottleneck.

## Blackboard

A shared board and no boss. Each agent reads the board, adds what it knows, and acts when it has something useful to add. Debugging is the usual example: one agent proposes a cause, another gathers evidence, a third challenges the finding.

It is the most flexible arrangement, the hardest to test and the easiest to get stuck in a loop. Choose it last, and only with every limit below stated.

**The system document must state:**

- Agents: each with the kind of entry it alone adds.
- Shared state: the board. The kinds of entry, who may write each kind, and what a valid entry looks like. Plain code checks every write and refuses the ones that are not valid or not from the right agent. Whether entries may be changed after writing, and by whom; the safe answer is that they are only ever added. How often each agent may read and write the board, enforced by the code that owns it.
- Handoffs: every write to the board is one. There are no others.
- Stopping: the condition under which a request is finished, as a test on the board that code can run. Since no agent owns the plan, something outside the agents has to own being done. Agreement among the agents is not that test: agents on the same model make the same mistakes, and a group of them settles on what all of them already knew.
- Limits: a cap on rounds or on entries per request, one budget for the request held by the code that owns the board, and the fallback answer when either runs out before the stopping condition holds.
- Escalation: what a person is shown at the limit. Usually the board itself.

**Each agent's specification takes:**

- Trigger: a change to the board, or a timer with a stated interval on which it reads the board.
- Output: one kind of entry.
- Non-goals: writing any other kind of entry, and deciding that the request is finished.
- The idle path matters most here. An agent with nothing useful to add must add nothing; say so in the Job or Escalation section. Agents that always answer are what make a blackboard loop.
- An agent that holds a fact the board lacks writes it, even when the board already points to an answer. The fact only one agent has is the one a group leaves out.
- Memory: only what the agent needs that is not on the board. If another agent would want it, it is an entry.

**How it fails.** No one owns the plan, so nothing notices when two agents pass the same question back and forth. The cap on rounds is what ends that, and the escalation at the cap is what makes the ending useful. The sign that the arrangement is more than the job needs is a board on which the entries always arrive in the same order: that is a pipeline.

## Guardrails every system needs

A guardrail is plain code outside the agents that enforces a check or a limit. Each of these needs a named place in code, stated in the system document:

- **A check at every handoff**, on its form, its age and whether it makes sense. Without one, bad output from one agent is treated as fact by the next.
- **A hop limit.** A cap on how many times one request may pass between agents, and escalation to a person when it is reached.
- **One budget per request, tracked in one place.** Cost grows with every agent call, and per-agent budgets alone do not bound it. Size it on the hardest real requests; a budget that fits the everyday ones runs out on those.
- **A fallback answer decided in advance**, for when the budget or the hop limit runs out. It is short and safe, not half-finished work.
- **A rate cap on everything shared.** A queue, an API or a board that several agents use has a limit on how often each may touch it. Agents that are each behaving sensibly will still flood a resource they compete for.
- **Separate write areas.** No agent can change another agent's files, instructions or process. Agents given conflicting jobs and the same access undo each other's work, and it gets worse from there.
- **A log of every message between agents**, complete enough to replay a failed request.
- **A check on the checkers.** Where a check is itself a model, a person reads a sample of its verdicts. Agreement from a checker on the same model as the agent it checks is weak evidence.

Give an agent the fact, not an instruction about the fact. Telling an agent to admit what it does not know does not replace the missing input and can make its answers worse. What it needs arrives in the handoff or through a tool.

Test the system with real cases. A system that passes on invented requests has shown only that it handles the requests its authors imagined.

## Building on pi-durable-template

The template builds one always-on agent from one `SPECIFICATION.md`. Nothing in it knows about a system, so a system of template agents is several separate builds, and the joins have to be made from what the template offers:

- **Joined by files.** Agents given the same workspace directory can pass work through it. One agent's `file` output is the path another agent's `file_drop` trigger watches. That is enough for a pipeline, and for a blackboard whose board is a directory. A shared workspace also lets each agent write over the others' files, and the template does not prevent it, so each specification names the paths that are its own.
- **Limits are per agent.** The template enforces a budget per wake, for each agent on its own. A hop limit, a budget across agents, a check between one agent's output and the next agent's trigger, a rate cap on anything shared, and a log of handoffs are all outside it.
- **A lead cannot reach a helper's queue.** Each agent's task queue is in its own state directory, which is outside every other agent's workspace, and the template's guard keeps tools inside the workspace. An orchestrator needs a dispatch tool built for it, or helpers that wake on files the lead writes.

List whatever the system needs that the template does not provide under Limits in the system document, as work to be built, so the gap is visible before the first agent is scaffolded.

## References

- [Building a Multi-Agent System: 3 Patterns, Explained Simply](https://kadhar.dev/blog/multi-agent-systems-from-scratch)
- [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems)
- [pi-durable-template](https://github.com/will-wright-eng/pi-durable-template)
