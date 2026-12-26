---
name: AI Dev Skills
description: An Agent Plugins bundle of on-demand skills for development reviews, documentation, content editing, and workflows.
---

# AI Dev Skills

On-demand skills for code reviews, testing, documentation, and workflows.
Use them with any technology stack.

## Install

### This repository's skills

**GitHub Copilot CLI:** install the whole [Agent Plugins](https://agent-plugins.org/) bundle.
Requires a current CLI with plugin support.

```bash
copilot plugin install olivomarco/ai-dev-skills
```

Start a new Copilot session after installation. No marketplace registration is needed.

**Individual skills or other agents:** use the [`skills` CLI](https://github.com/vercel-labs/skills)
for Claude Code, Codex, Cursor, OpenCode, and other supported agents.

```bash
# Choose skills and target agents interactively
npx skills add olivomarco/ai-dev-skills
# Install one skill
npx skills add olivomarco/ai-dev-skills --skill humanize-content
# List available skills
npx skills add olivomarco/ai-dev-skills --list
# Install all skills to Claude Code without prompts
npx skills add olivomarco/ai-dev-skills --all -a claude-code -y
```

Choose one installation method per agent to avoid loading duplicate copies of
the same skills.

### Optional third-party skills

Install these separately; **they are not included in this repository's plugin**.
Choose the ones you need.

```bash
# Coding
npx skills add mattpocock/skills
npx skills add humanlayer/skills --skill show-me
npx skills add anthropics/skills --skill skill-creator
copilot plugin marketplace add DietrichGebert/ponytail
copilot plugin add ponytail@ponytail

# Drawings and diagrams
npx skills add coleam00/excalidraw-diagram-skill
npx skills add Agents365-ai/drawio-skill
npx skills add claude-office-skills/skills --skill diagram-creator
npx skills add jimliu/baoyu-skills --skill baoyu-infographic
npx skills add cathrynlavery/diagram-design
npx skills add agilek/wireframer-skill

# Documents, PDFs, spreadsheets, and slides
npx skills add anthropics/skills --skill docx pdf xlsx pptx

# Graphics and animations
npx impeccable install
npx skills add emilkowalski/skills
```

### Manage the Copilot plugin

```bash
copilot plugin list
copilot plugin update ai-dev-skills
```

## Skills

### Code Quality

| Skill | What it does | Changes code? |
| --- | --- | --- |
| [`dry-consolidation`](skills/dry-consolidation/SKILL.md) | Finds duplication/inconsistency and proposes shared building blocks | No (reports) |
| [`stale-code-check`](skills/stale-code-check/SKILL.md) | Detects dead/obsolete code, deps, config, and assets | No (reports) |
| [`kiss`](skills/kiss/SKILL.md) | Removes repetition, low-value detail, and unnecessary structure while preserving correctness | Yes or no; depends on the task |

### Planning & Design

| Skill | What it does | Changes code? |
| --- | --- | --- |
| [`grill-for-goal`](skills/grill-for-goal/SKILL.md) | Resolves delegated design decisions through an independent decision agent | No (records decisions) |
| [`plan-product`](skills/plan-product/SKILL.md) | Turns a product goal into a complete spec, coverage matrix, and phased tickets | No (writes planning documents) |

### Content

| Skill | What it does | Changes code? |
| --- | --- | --- |
| [`humanize-content`](skills/humanize-content/SKILL.md) | Applies a saved voice to writing and revision; cuts filler, stale content, and needless complexity | No code; saves voice preferences and optionally edits prose files |

`humanize-content` is model-invoked for prose tasks, including user-facing replies;
you do not need to type `/humanize-content`. On first use, it asks you to choose a
voice and saves it in `TONE-OF-VOICE.md` at the working project's root. Later runs
read that file automatically. A different voice requested for one task leaves the
saved default unchanged unless you ask to update it. When you correct a pattern that
is likely to recur, the skill adds it to an **Avoid** list in the same file.

Automatic invocation depends on the host agent discovering the installed skill.
The writing section in [sample `AGENTS.md`](sample-AGENTS.md) also provides an
explicit invocation rule for your repository.

### Workflow & Productivity

| Skill | What it does | Changes code? |
| --- | --- | --- |
| [`youtube-transcript`](skills/youtube-transcript/SKILL.md) | Downloads available YouTube captions via `yt-dlp` and summarizes the captured text | No (writes transcripts) |

## Skill evaluation cases

Each skill's `evals/evals.json`, when present, contains prompts, expected results,
and checkable expectations. Input paths in `files` are relative to that skill.
Before invoking a skill, copy its listed inputs into a fresh working directory
for each case and comparison variant; keep bundled fixture originals unchanged.
Expected results describe success criteria, not measured outcomes.

## Repository instructions template

Use the reusable [sample `AGENTS.md`](sample-AGENTS.md) as a starting point for
your repository instructions. It is not applied automatically by the plugin.

```bash
curl -o AGENTS.md https://raw.githubusercontent.com/olivomarco/ai-dev-skills/main/sample-AGENTS.md
```
