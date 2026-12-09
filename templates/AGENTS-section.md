## Workstreams and reports

<!-- Paste into AGENTS.md or CLAUDE.md. -->

- Work where you were launched. Create a worktree only when the user asks for a new stream,
  or when you are on `main` with code to change.
- Open a stream with `scripts/workstream new <slug> [--type feat] [--base REF] [--service NAME ...] [--prepare]`.
  It creates the sibling `../<repo-name>-<slug>` (or uses `AGENT_WORKTREE_PREFIX` from
  `.agent-slots.conf`). A new branch `<type>/<slug>` starts from the default base unless you pass
  `--base`. Request runtime resources with `--service` or `--prepare` when AgentSlots is installed.
- Several agents may share one worktree. There is no owner, no task record and no handoff.
  Commit with explicit paths, never `git commit -a`.
- `scripts/workstream ls` shows every tree with its branch and slot. `scripts/workstream done
  <slug>` releases the slot and removes the tree and branch. It requires a clean tree and commits
  already on the local base, exactly matching committed content after a squash merge, or a PR
  that GitHub reports as merged with the same head. In all three cases it deletes the branch on
  `origin` if its tip matches the worktree head. Inspect remaining differences before using
  `--force`, which can discard local work and leaves the remote branch in place.
- Reviews, audits and questions: no tree, no tracked edits. Reply with HTML in the scratchpad or
  an artifact.
- Coding work keeps its spec and progress pages in the tree's root-level `doc/`. Rewrite
  progress in place.
- Open a PR with `gh pr create`. If installed, `scripts/merge-when-green <pr>` waits for the
  checks and squash-merges that head. Otherwise, wait for CI to pass before merging. Never push `main`.
  After the PR merges, run `scripts/workstream done <slug>`.
- Bugs: find the root cause, record a failing check first, change one thing at a time.
