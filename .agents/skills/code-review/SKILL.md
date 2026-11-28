---
name: code-review
description: Independently review WhatsApp Bot changes in a fresh read-only context. Use at implementation handoff or when the user requests a review of changes.
---

# Code review

Start each review pass with a fresh-context subagent using `collaboration.spawn_agent` with `fork_turns="none"` where available. Supply the absolute project root, the user's relevant requirements, the scope and changed files, and this review brief. When Git is unavailable or has no commits, supply the known pre-change state and exact new or changed files. If a fresh reviewer is unavailable, record that independent review is pending.

Review brief:

- Read `AGENTS.md` and the relevant documents from `Docs/README.md`. Inspect the actual staged, unstaged, and relevant untracked changes, or the stated baseline and files before the first commit. Preserve unrelated work. Remain read-only and leave file edits, tests, external actions, and follow-up delegation to the implementation agent.
- For runtime changes, trace the normal message path and check scope and consent gates before provider calls, media access, or sends. Check replay and reconnect behavior, quota accounting, provider failures, storage, and secret boundaries where the change touches them. For documentation changes, check the contract, links, and claims against available evidence.
- Report only actionable issues introduced in scope. For each issue, give priority (`P0`–`P3`), file and line, the triggering scenario, and impact. Explicitly state when there are no actionable findings and mention material verification gaps.

The implementation agent validates findings and makes any fixes. Close the review after an independent pass on the latest affected files finds no actionable issues.
