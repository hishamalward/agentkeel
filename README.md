<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/261005-brand-banner-dark-asset.svg">
    <img src="docs/261005-brand-banner-light-asset.svg" width="100%" alt="AgentKeel — One worktree per stream of work">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/hishamalward/agentkeel/actions/workflows/validate.yml"><img src="https://github.com/hishamalward/agentkeel/actions/workflows/validate.yml/badge.svg" alt="validate"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2f5bd3" alt="License: MIT"></a>
</p>

## Retired · use [AgentSlots](https://github.com/hishamalward/agentslots)

AgentSlots now handles Git worktrees, optional runtime services and checked PR merges.
Follow the [AgentSlots quickstart](https://github.com/hishamalward/agentslots/blob/main/QUICKSTART.md)
and use its `slots` skill. This repository preserves prior releases and their history.

| Previous command | Current command |
| --- | --- |
| `scripts/workstream new`, `ls`, `done` | `scripts/slots new`, `ls`, `done` |
| `scripts/merge-when-green 42` | `scripts/slots merge 42` |
| `scripts/agent-slots attach` | `scripts/slots attach` |

<details>
<summary>Historical 1.2.0 documentation</summary>

AgentKeel [v1.2.0](https://github.com/hishamalward/agentkeel/releases/tag/v1.2.0) gives each
stream of work its own Git worktree beside the repository. Agents can share the tree and attach
runtime resources when needed. The optional `merge-when-green` script waits for pull request
checks, then squash-merges the checked commit.

The last release with lifecycle hooks was `v0.12.0`. The 1.0 rewrite retired task declarations
and worktree ownership so agents could choose when to open a tree and share it.
See the [October 2026 design review](docs/keel-simplification-review.html) for the original design and migration.

## What you get

| File | What it is |
|---|---|
| `bin/workstream` | Create, list, and close worktrees with `new`, `ls`, and `done`. Run `selftest` to check the installation. Uses Bash and Git, with optional GitHub CLI and AgentSlots integration. |
| `bin/merge-when-green` | Optional. Waits for the checks on the exact PR head, then squash-merges that head. Bash and `gh`. |
| `skills/workstream/SKILL.md` | The agent's doorway: when to open a tree and which resources to attach. |
| `templates/AGENTS-section.md` | The convention, ready to paste into `AGENTS.md` or `CLAUDE.md`. |
| `templates/claude-settings-snippet.json` | Native Claude Code deny/ask rules that replace the old guards. |

## Install

From your repository root, install the worktree script and run its self-test.

```bash
mkdir -p scripts
curl -fsSL https://raw.githubusercontent.com/hishamalward/agentkeel/v1.2.0/bin/workstream -o scripts/workstream
chmod +x scripts/workstream
scripts/workstream selftest
```

To wait for checks in a repository without required checks on the base branch, also install
`merge-when-green`. It uses the GitHub CLI (`gh`).

```bash
curl -fsSL https://raw.githubusercontent.com/hishamalward/agentkeel/v1.2.0/bin/merge-when-green -o scripts/merge-when-green
chmod +x scripts/merge-when-green
scripts/merge-when-green 42            # waits for all checks of PR 42, then squash-merges that head
MERGE_CHECK=ci scripts/merge-when-green 42   # waits for the one check run named "ci"
```

Then paste `templates/AGENTS-section.md` into your `AGENTS.md`, and the deny/ask rules from
`templates/claude-settings-snippet.json` into `~/.claude/settings.json`. For the skill, symlink
`skills/workstream` into `~/.claude/skills/`, or install the repository as a Claude Code plugin
(skills only, no hooks):

```bash
claude plugin marketplace add hishamalward/agentkeel
claude plugin install agentkeel@agentkeel
```

## Use

```
scripts/workstream new weekly-recap --type feat           # sibling ../<prefix>weekly-recap on feat/weekly-recap
scripts/workstream new metro-port --type fix --service web --service db
scripts/workstream ls
scripts/workstream done weekly-recap                      # after the PR merges
```

- The path is computed from the repository root, never from the shell's cwd, so a tree can never
  end up nested inside another. The sibling prefix comes from `AGENT_WORKTREE_PREFIX` in
  `.agent-slots.conf` when present, otherwise `<repo-name>-`.
- To attach runtime resources, install [AgentSlots](https://github.com/hishamalward/agent-slots)
  in the repository and pass `--service` or `--prepare`. If the helper is missing, `new`
  creates the worktree and reports that it could not attach a runtime.
- After merging, update the local base branch and run `done`. It accepts a clean worktree when
  its commits are on the local base, its committed files match the base exactly, or `gh` finds
  a merged PR for the branch with the same head commit.
- `done` releases any attached slot, removes the worktree and local branch, and deletes the
  branch on `origin` if its tip still matches the worktree head. Inspect any remaining changes
  before using `--force`. Forced cleanup can discard local work and leaves the remote branch in place.

## The convention

Work where you were launched. Open a new tree only when the user asks for a new stream or when
you are on `main` with code to change. Reviews and questions get no tree. Ship with a pull
request. Use `scripts/merge-when-green <pr>` when installed, or wait for CI to pass before
merging. Protect `main` with a GitHub ruleset. The full convention is in
[the agent instructions template](templates/AGENTS-section.md).

## License

MIT.

</details>
