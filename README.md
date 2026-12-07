# will-wright-eng skills

Agent skills have become a key component in constructing context for workflows and agent-driven development. My approach has been to take inspiration from others in the developer community -- copying, reworking, and creating net new skills from articles I find inspiring!

> Nothing is original. Steal from anywhere that resonates with inspiration or fuels your imagination. Devour old films, new films, music, books, paintings, photographs, poems, dreams, random conversations, architecture, bridges, street signs, trees, clouds, bodies of water, light and shadows. Select only things to steal from that speak directly to your soul. If you do this, your work (and theft) will be authentic. Authenticity is invaluable; originality is non-existent. And don’t bother concealing your thievery - celebrate it if you feel like it. In any case, always remember what Jean-Luc Godard said: “It’s not where you take things from - it’s where you take them to."
>
> - Jim Jarmusch

Browse this collection on [skills.sh](https://www.skills.sh/will-wright-eng/skills), including per-skill security audits.

## Install

```bash
bunx --bun skills add https://github.com/will-wright-eng/skills
```

This command uses the [vercel-labs/skills](https://github.com/vercel-labs/skills) CLI to implement skills in this repo.

## Update

```bash
bunx --bun skills update
```

Updates all installed skills; pass a name to update one (`bunx --bun skills update design-readiness`). The CLI has no version pinning — `update` re-fetches whatever is at the head of each source repo — so review the diff after updating.

## Skill Self-Containment

Every skill in this repo installs standalone. Cross-skill file references (`../other-skill/DOC.md`) are an antipattern: the [skills CLI](https://github.com/vercel-labs/skills) installs skills individually (`--skill <name>`, `skills use`, direct skill URLs) with no dependency resolution, so a link into a sibling skill directory dangles unless the whole repo happens to be installed. Shared docs are instead vendored into each skill that needs them, marked with a provenance comment (`<!-- Vendored verbatim from ... -->`). Vendored copies are updated by re-copying their source, never by editing in place.

## Security Scanning

Pull requests that add or modify a skill run [cisco-ai-skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) over the changed skills in static mode (YAML/YARA rules plus behavioral dataflow, no LLM). The [scan workflow](.github/workflows/skill-scan.yml) posts the results as a PR comment and fails on HIGH or CRITICAL findings. `bash scripts/scan_skills.sh [skill...]` reproduces the scan locally; the policy is `scripts/skill-scanner-policy.yaml`. Static rules miss semantic risks such as the indirect-prompt-injection exposure the skills.sh audits flag, so treat a clean scan as a floor, not a verdict.

## Original Skills

### Autoresearch

Two sequential skills for adding a verifiable autonomous experiment loop to a git repository, generalized from [karpathy/autoresearch](https://github.com/karpathy/autoresearch).

After install, invoke them in order: `autoresearch-verify` → `autoresearch-program`. Once `program.md` is generated, hand it to a fresh agent session and the loop runs from there.

| Skill | Purpose |
| --- | --- |
| `autoresearch-verify` | Check that the repo fits the method, then build a repo-specific verifier script with `light` (per-candidate metric), `heavy` (integrity conditions) and `blind` (held-out check only the human runs) modes. The verifier rejects edits outside the mutable scope, carries a measured run-to-run noise margin, and owns the results log; the skill finishes by confirming it fails a scope violation, a broken candidate, and a cheating candidate. |
| `autoresearch-program` | Generate `program.md` at the repo root — the operating directive a fresh agent session uses to run the loop — with scope, a noise-aware acceptance rule, an experiment cap, a stagnation rule, a notes file for resuming after context compaction, and a final report. |

The loop design departs from Karpathy's original in ways drawn from Anthropic's guidance and 2026 studies of autoresearch loops:

- The directive uses plain rules with reasons and explicit stop conditions instead of "NEVER STOP" emphasis, following [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2).
- The held-out `blind` mode answers the finding in [Beneath the Diff](https://arxiv.org/abs/2609.00077) that gains inside the loop diverge from gains on independent evaluation.
- The noise margin, the notes file, and the stagnation rule answer failure modes reported in [How Do Agents Fail on AutoResearch](https://arxiv.org/pdf/2608.14905) and [AutoResearch at Production Scale](https://arxiv.org/pdf/2609.30541): differences inside validation noise, repeated experiments, and stalled loops.

[`docs/program.karpathy.md`](docs/program.karpathy.md) keeps Karpathy's original `program.md` for comparison.

### Design & Documentation

Self-contained skills covering the design-doc lifecycle: verify a design before building, distill what was built into ADRs, and keep the domain glossary sharp. Each writes only on explicit confirmation.

| Skill | Purpose |
| --- | --- |
| `design-readiness` | Audit a design/implementation/proposal doc for consistency with the codebase, ADRs, and `CONTEXT.md`, plus completeness of definition, then interview through drift fixes and open design decisions — interview answers are the approval, so the revised doc is applied once findings are resolved. |
| `distill-adrs` | Distill existing implementation docs (plans, design docs, RFCs) into ADRs — extracts candidate decisions, verifies each against the code, and confirms them one at a time before writing. |
| `create-context` | Build or refine a `CONTEXT.md` glossary — explores the codebase for candidate domain terms, then confirms each term, relationship, and ambiguity one at a time before writing. |

### Refactoring

| Skill | Purpose |
| --- | --- |
| `anneal` | Carve a god module into stable and volatile pieces along evidence from git history — hotspot ranking via the [hc](https://github.com/will-wright-eng/hc) CLI (raw-git fallback when absent), a three-axis autopsy of the target file, a seam-by-seam interview, and a strangler-fig migration plan with a measurable baseline. |
| `prune-comments` | Aggressively delete comment narration that restates the code — including "pseudo-why" comments whose reason is already visible and step-heading comments over blocks — and condense verbose why-comments and doc comments to terse technical language; doubt resolves toward deletion. Scoped to the diff against a base branch by default (path sweep on request), optionally driven under a target comment ratio, never touching semantic comments (directives, pragmas, license headers) or genuine why-comments, and modifying comments only: never code, never markdown. |

`anneal` vendors a copy of `domain-modeling`'s ADR-FORMAT.md, plus LANGUAGE.md (architectural vocabulary), originally from `improve-codebase-architecture` and now maintained here since upstream folded it into `codebase-design` — see [Skill Self-Containment](#skill-self-containment).

### Writing

| Skill | Purpose |
| --- | --- |
| `blog-antipatterns` | Review a markdown blog post against Michael Lynch's [Anti-Patterns in Software Blogging](https://refactoringenglish.com/blog/anti-patterns-software-blogging/) — meandering intros and preamble, assumed reader knowledge, links standing in for explanation, sequel openings, excessive formality, and mobile overflow / low-contrast text. Names the post's reference reader first, then reports each finding with its line and a paste-ready rewrite; rendering issues markdown can't settle become targeted manual checks. Read-only. |

### Auditing

| Skill | Purpose |
| --- | --- |
| `threads-audit` | Audit whether a repo's recent changes match what was asked of the coding agents — collects the intents from the prompts in captured [Atuin](https://github.com/atuinsh/atuin) threads, across every agent and worktree of the project, and judges each against the net git diff of the same window (last 14 days, since the last tag, or a named base): met, partly met, not met, or contradicted, plus the user's own changes no intent accounts for. Read-only. |
| `state-machine-audit` | Find a subsystem's explicit and implicit state machines, classify each with evidence, and document states, invariants, and `states × events` transition tables in one living document — retries, duplicate delivery, and races are columns in the table. Proves which invalid states the code can actually reach (cited code path or failing test; the rest goes in an Unverified list), groups findings by root cause, ranks them by impact, then fixes them with regression tests while keeping the document current. |
| `assess-test-suite` | Assess a test suite against the verification practice in [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/). Classifies every test on two axes — scope (unit, integration, E2E) by what actually runs, and oracle (interaction, example, snapshot, property, differential) by where the expected answer comes from — plus health tags (flaky, slow, cannot-fail, not agent-runnable). Maps user-facing features to E2E coverage, proposes a ranked refactor toward E2E, property and differential tests, and closes with a short note on the refactor's CI/CD runtime impact. Writes the assessment only on confirmation; never edits tests. |

`threads-audit` requires the [`atuin`](https://github.com/atuinsh/atuin) CLI with thread capture on (`atuin threads enable`), plus `git` and `jq`.

`assess-test-suite` takes its value ranking from that article, which describes the Claude Code team's own practice rather than an industry standard; the skill's reports say so. It reads CI history (rerun rate, job durations) with an authenticated [`gh`](https://cli.github.com) CLI on GitHub Actions repos; without one, those numbers are estimated and labeled as such.

`state-machine-audit` expands a prompt shared by Trevin Chow (@trevin), itself building on Steve Ruiz's (@steveruizok) "find all of the implicit state machines in my app":

![Trevin Chow's post quoting Steve Ruiz, the source prompt for state-machine-audit](docs/steve-ruiz.png)

### Agent Scaffolding

| Skill | Purpose |
| --- | --- |
| `agent-specification` | Write or review the specification of an agent, or of a system of several, through a one-question-at-a-time session. Chooses the arrangement first — one agent, pipeline, orchestrator, or blackboard, after [Building a Multi-Agent System: 3 Patterns, Explained Simply](https://kadhar.dev/blog/multi-agent-systems-from-scratch) — defaulting to one agent until the user can say what each further agent would own. Settles one eleven-section `SPECIFICATION.md` per agent and, for more than one agent, a `SYSTEM.md` stating the handoffs, shared state and its rate caps, hop limit, single budget, fallback answer, and message log. Works in a fresh repo or against one role of an existing system, where it reads the code first, records what the host system fixes, and offers a test tying each document's limits to the code. Evaluates every document for scope failures and writes only on confirmation. |
| `new-pi-durable-agent` | Scaffold an always-on, long-running agent in a fresh repo from [pi-durable-template](https://github.com/will-wright-eng/pi-durable-template), starting from a settled `SPECIFICATION.md` — the markdown document that scopes the agent and is loaded as its instructions on every wake. Takes an optional path to the specification (default: `SPECIFICATION.md` in the repo root) and stops if none exists; it does not write or review one. Three gated phases: check only that the specification can be built (every section the template's `check` requires, and every `AgentDefinition` value readable from it), copy in the template without its history, then shape only `src/agent.ts`, its tools, the dry-run script, tests, and environment to the specification. Verifies with the template's check, tests (including a kill test), and a dry-run wake, and installs the service only on an explicit yes. |

`agent-specification` is based on two articles:

- [Building a Multi-Agent System: 3 Patterns, Explained Simply](https://kadhar.dev/blog/multi-agent-systems-from-scratch) (Kadharmoideen Fadurudeen, June 2026) is the source of the three multi-agent arrangements, the four-question sequence for choosing between them and one agent, and the guardrails: a check at every handoff, a hop limit, one budget per request, a fallback answer decided in advance, and a replayable message log.
- [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems) (Anthropic, August 2026) is the evidence for the skill's caution and the source of four of its checks. Its experiments found that agents work well together when they treat each other as tools with defined inputs and outputs, and that similar agents repeat each other's mistakes, settle on what they all already knew, flood resources they compete for, and sabotage each other over conflicting goals. From it the skill takes a rate cap on everything shared, separate write areas with no reach into another agent's files or process, a stopping condition that is never "the agents agree", and code that assigns parallel copies their slice of the work.

`new-pi-durable-agent` fetches the template at runtime and treats it as the source of truth for specification sections and command names; it stops if the template is unreachable.

## Replicated Skills

Copied verbatim from their source repos — replicating third-party skills (after reading them) reduces prompt-injection risk versus installing from a remote source that can change underneath you.

Each replicated skill is mapped to its upstream path in `scripts/replicated-skills.json`. `bash scripts/check_replicated_skills.sh` diffs every copy against the upstream ref and exits non-zero on drift; the [drift workflow](.github/workflows/replicated-skills-drift.yml) runs the same check on pull requests (commenting the diff on the PR), weekly, and on demand — informational only, it never blocks a PR. The lint fixers are excluded from these directories so the copies stay byte-for-byte. To resync a skill, re-copy it from the commit the report links to and review the diff — never hand-edit a copy.

### Architecture

From [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering).

| Skill | Purpose |
| --- | --- |
| `improve-codebase-architecture` | Scan for deepening opportunities — refactors that turn shallow modules into deep ones — present them as a visual HTML report, then grill through whichever one you pick. User-invoked only. |
| `codebase-design` | Shared deep-module vocabulary (module, interface, depth, seam, adapter, leverage, locality) and principles, plus guides for deepening a cluster by dependency category and designing an interface several ways in parallel. |
| `domain-modeling` | Build and sharpen a project's domain model — challenge terms against `GLOSSARY.md`, update it inline as terms resolve, and offer ADRs only for hard-to-reverse, surprising trade-offs. |

Upstream, `improve-codebase-architecture` is composed from other skills: it calls `codebase-design`, `grilling`, and `domain-modeling` through the Skill tool, so all four are replicated together. This is a deliberate exception to [Skill Self-Containment](#skill-self-containment) — installing `improve-codebase-architecture` on its own leaves those calls unresolved. `improve-codebase-architecture` and `domain-modeling` read and write `GLOSSARY.md`, where this repo's design skills use `CONTEXT.md`.

### Productivity

From [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md).

| Skill | Purpose |
| --- | --- |
| `grilling` | Relentless interview that stress-tests a plan, decision, or idea — maps the decisions as a tree and asks every currently answerable question in numbered rounds with a recommended answer for each, dispatching sub-agents to look up facts instead of asking. |

### Code Style

From [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md). The upstream plugin also ships Node lifecycle hooks for always-on activation and a statusline badge; only the skill is replicated here.

| Skill | Purpose |
| --- | --- |
| `ponytail` | Lazy senior dev mode — the smallest change that fully solves the task, climbing a ladder (YAGNI → reuse → stdlib/platform → installed dep → one line → minimum) before writing code, never cutting validation, error handling, security, or accessibility. Non-trivial logic leaves a small test, and each reply closes with what was skipped and any risk. Supports `lite` / `full` / `ultra` intensity levels. |

### Coding Guidelines

From [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/skills/karpathy-guidelines/SKILL.md).

| Skill | Purpose |
| --- | --- |
| `karpathy-guidelines` | Behavioral guidelines to reduce common LLM coding mistakes, derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) — think before coding, simplicity first, surgical changes, goal-driven execution. |

Checked against Karpathy's 2026 public statements as of 2026-08-31: no conflicts. His [Sequoia Ascent talk (Aug 2026)](https://karpathy.bearblog.dev/sequoia-ascent-2026/) still criticizes agent output as "bloated, copy-pasted, awkwardly abstracted, brittle," and his ["agentic engineering" framing](https://singjupost.com/andrej-karpathy-from-vibe-coding-to-agentic-engineering-w-stephanie-zhan-transcript/) (spec design, eval design, diff review) maps onto the skill's goal-driven-execution guideline. The skill's caution bias reads slightly conservative next to his shift toward agent autonomy (~80% agent-written code, [AutoResearch](https://www.nextbigfuture.com/2026/03/andrej-karpathy-on-code-agents-autoresearch-and-the-self-improvement-loopy-era-of-ai.html)), but his answer to autonomy is verifiability, which is that same guideline. The source tweet (Jan 2026) postdates his vibe-coding-to-agentic-engineering shift.

### Git Worktrees

From [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk/blob/main/skills/worktrunk/SKILL.md). The `reference/` docs the skill reads at runtime are copied alongside it so the skill installs standalone (see [Skill Self-Containment](#skill-self-containment)); upstream syncs them from [worktrunk.dev](https://worktrunk.dev), so refresh by re-copying the whole directory. Requires the [`wt`](https://worktrunk.dev) CLI.

| Skill | Purpose |
| --- | --- |
| `worktrunk` | Guidance for the `wt` git-worktree CLI — which worktree a command acts on, user vs. project config (`~/.config/worktrunk/config.toml` vs. `.config/wt.toml`), lifecycle hooks, LLM commit-message generation, aliases, and escalating hook approvals to the user rather than passing `--yes`. |

## User-Level CLAUDE.md

Skills in this repo handle task-level behavior; global preferences live in `~/.claude/CLAUDE.md`, which Claude Code applies to every project. That file is managed with [gists3](https://github.com/will-wright-eng/gists3) (`g3`), an S3-inspired CLI that treats a GitHub gist as a bucket and its files as keys — the canonical copy lives in [this gist](https://gist.github.com/will-wright-eng/b1e652a05136107f461cd796103508cc). `g3 link` creates the local working copy, and `g3 push` / `g3 pull` sync edits with guards against overwriting unseen remote changes, giving the file free versioned storage without a full dotfiles repo.

## Other Repos

- [Learning Opportunities: A Claude Code and Codex Skill for Deliberate Skill Development](https://github.com/DrCatHicks/learning-opportunities)
