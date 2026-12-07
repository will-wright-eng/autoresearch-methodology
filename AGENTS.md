# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A collection of Claude Code skills, packaged as a plugin (`.claude-plugin/plugin.json`, name `will-wright-eng-skills`) and installable via `bunx --bun skills add https://github.com/will-wright-eng/skills`. There is no build or test suite — everything is markdown.

## Commands

This repo uses [prek](https://github.com/j178/prek) (a pre-commit-compatible runner) with the standard `.pre-commit-config.yaml`.

```bash
prek run --all-files   # lint: markdownlint (--fix, non-blocking), codespell, shellcheck, shfmt (-w), whitespace/EOF fixers, agentskills spec validation
prek install           # one-time hook setup
bash scripts/check_replicated_skills.sh [--stat] [skill...]   # diff replicated skills against upstream (--stat: +/- counts only); exit 1 on drift
bash scripts/scan_skills.sh [skill...]                        # static security scan (cisco-ai-skill-scanner, no LLM); exit 1 on HIGH/CRITICAL
```

`.github/workflows/skill-scan.yml` runs `scan_skills.sh` on PRs over the skills the PR adds or modifies and upserts a sticky PR comment with the findings. The scanner version is pinned in the script; rule tuning lives in `scripts/skill-scanner-policy.yaml`.

Skill directories are validated against the [agentskills.io spec](https://agentskills.io/specification) via `bash scripts/validate_skill.sh skills/<name>` — run locally by the `agentskills-validate` prek hook (requires `uv`) and in CI by `.github/workflows/validate-skills.yml`. The script strips Claude Code frontmatter extensions (`argument-hint`, `context`, etc. — see `CLAUDE_CODE_FIELDS` in the script) from a temp copy before running `uvx --from skills-ref agentskills validate`, since the spec disallows them; skills using those fields are a deliberate spec deviation and can't be uploaded to claude.ai as-is.

Codespell false positives go in `.codespell-ignore`. Markdownlint disables MD013 (line length), MD033 (inline HTML), MD041 (first-line heading), and MD003/MD020/MD021 — headings ending in `#` (e.g. `## C#`) are misparsed as closed ATX, which the MD020 fixer mangles and MD003 false-flags.

## Structure

- Each skill is a directory under `skills/<name>/` containing a `SKILL.md` with YAML frontmatter (`name`, `description`). The description must include concrete "Use when..." trigger phrases — it is what the agent matches against when deciding to invoke the skill.
- Supporting reference docs live beside `SKILL.md` (e.g. `ADR-FORMAT.md`, `CONTEXT-FORMAT.md`, `program.template.md`) and are read by the skill at runtime.
- `docs/` holds reference material the README links to: Karpathy's original `program.md` (comparison only — the skills do not read it) and the source image for `state-machine-audit`.

## Adding or Changing Skills

- Register every new skill in `.claude-plugin/plugin.json` **and** in the README table under the correct provenance section.
- **Cross-skill file references are an antipattern.** Every skill must be self-contained: never link to files in sibling skill directories — the skills CLI installs skills individually with no dependency resolution, so cross-skill links dangle. Vendor a copy into the skill's own directory with a provenance comment instead, and update vendored copies only by re-copying their source. (In replicated skills, keep the prose verbatim but repoint cross-skill links to vendored copies, and note the deviation in the README.) See the README's "Skill Self-Containment" section.
- README is organized by provenance: **Original Skills** (authored here) vs **Replicated Skills** (copied verbatim from third-party repos to reduce prompt-injection risk). Don't rewrite replicated skills — updates should come from re-reading the upstream source.
- Replicated skills are tracked in `scripts/replicated-skills.json` (upstream repo, ref, upstream→local path map, and an `ignore` list for files vendored from sibling skills). `scripts/check_replicated_skills.sh` diffs each against upstream; `.github/workflows/replicated-skills-drift.yml` runs it on PRs (posting a sticky comment with the diff), weekly, and on dispatch, and fails on any drift. When adding a replicated skill: copy it byte-for-byte, add it to the manifest, **and** add its directory to the `replicated_skills` exclude regex in `.pre-commit-config.yaml` — the markdownlint/whitespace fixers otherwise rewrite the copy and the drift check goes red. Resync by re-copying from upstream, never by hand-editing.
- Skills are coupled in places: the `autoresearch-*` pair runs sequentially (verify → program) and shares the verifier interface — modes, JSON fields, `--record`, and the results log are specified in `autoresearch-verify` and consumed by `autoresearch-program`'s template, so change them together; `improve-codebase-architecture` calls `codebase-design`, `grilling`, and `domain-modeling` through the Skill tool (upstream's design — replicate and resync the four together); `anneal` vendors a copy of `domain-modeling`'s ADR-FORMAT.md (re-copy from the source when it changes — never edit the copy) and owns its LANGUAGE.md, whose upstream source no longer exists, and shells out to the external [hc](https://github.com/will-wright-eng/hc) CLI (raw-git fallback when absent); the design/docs skills (`design-readiness`, `distill-adrs`, `create-context`) share conventions — ADRs in `docs/adr/`, `CONTEXT.md` glossary in repo root, one-question-at-a-time interviews, and writing only on explicit user confirmation. Keep these conventions consistent across skills when editing.
