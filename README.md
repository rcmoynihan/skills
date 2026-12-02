# skills

Riley's personal collection of agent skills and resources, packaged as a Claude Code plugin.

## Layout

```
.claude-plugin/
  plugin.json          # plugin manifest (name, description, version, author)
agents/
  <agent>.md           # custom subagents a skill dispatches by name (flat — no subdirs)
skills/
  <skill-name>/
    SKILL.md           # one skill per directory
```

Skills under `skills/` and agents under `agents/` are auto-discovered — there's no need to list
them in the manifest.

## Where skills write artifacts

Skills that produce artifacts — review reports and PR response plans — write them to a single
dedicated dir under the OS temp dir:

```
${TMPDIR:-/tmp}/code-goblin-pro/
```

`${TMPDIR:-/tmp}` is the base (honoring a per-user `$TMPDIR` on macOS, falling back to `/tmp`); the
`code-goblin-pro/` subdir namespaces every skill's files in one place, keyed by run (e.g.
`pr-<ref>-review.md`). Any new skill that writes scratch or deliverable files uses this dir.

## Skills

### Review and pull-request workflow

| Skill | Invoke with | What it does |
|---|---|---|
| `deep-review` | `/deep-review` | Produces a multi-persona, report-only review of a branch or pull request. |
| `post-review-comments` | `/post-review-comments` | Posts a completed review report's findings to a pull request, primarily as inline comments. |
| `review-and-comment` | `/review-and-comment` | Runs a review and posts its findings without pausing for report review. |
| `plan-pr-comment-responses` | `/plan-pr-comment-responses` | Turns pull-request review feedback into a comment-by-comment response and implementation plan. |
| `execute-pr-response-plan` | `/execute-pr-response-plan` | Implements an approved response plan, verifies it, drives CI green, and posts and resolves applicable replies. |
| `auto-resolve-pr-comments` | `/auto-resolve-pr-comments` | Runs the PR-comment planning and execution flow end to end. |

### Agent utilities

| Skill | Invoke with | What it does |
|---|---|---|
| `handoff` | `/handoff` | Compacts the current conversation into a handoff document for another agent. |
| `interrupt-resume` | `/interrupt-resume` | Resumes a task interrupted before completion. |
| `hello-world` | `hello world` | Verifies that the plugin is installed and working. |

Skills with `disable-model-invocation: true` are slash-command only. The other skills may also be
selected by Claude when their descriptions match the request; every skill remains available as its
listed slash command.

Several skills dispatch plugin agents by name. `deep-review` uses the `code-review-*` review panel.

## Adding a skill

Create `skills/<skill-name>/SKILL.md` with YAML frontmatter:

```markdown
---
name: my-skill
description: One line describing what the skill does and when to use it.
disable-model-invocation: true   # optional: slash-command only, never auto-triggered
---

# My Skill

Instructions for Claude go here.
```

If you allow model invocation (omit the flag), keep the `description` specific about *when* to
trigger — that's how Claude decides to select it. Supporting files (scripts, references, templates)
can live alongside `SKILL.md` in the same directory.

## Installing locally

Add this repo as a plugin marketplace and install it:

```
/plugin marketplace add /Users/rmoynihan/misc/skills
/plugin install code-goblin-pro
```

Then verify it works by asking Claude to run the `hello-world` skill.
