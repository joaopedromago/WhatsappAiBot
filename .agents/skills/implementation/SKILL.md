---
name: implementation
description: Implement changes to the WhatsApp Bot project files, configuration, or documentation and hand them off after verification and fresh-context review. Use for requested edits and fixes.
---

# Implementation

1. Read [AGENTS.md](../../../AGENTS.md), check the working tree and existing changes, and locate the applicable contracts through the [docs index](../../../Docs/README.md) and `rg`. Use the files on disk as the baseline if Git has yet to be initialized.
2. Make the scoped change through the normal entry point. For runtime changes, verify the affected group, participant, provider, and persistence boundaries with synthetic fixtures. Use the smallest check that can demonstrate each affected behavior. Keep live WhatsApp sessions and real messages outside routine checks.
3. Update each affected contract, index new docs, clear shipped backlog entries, and append a dated history entry for the completed changes and their verification. Keep design status accurate.
4. Start a fresh read-only [$code-review](../code-review/SKILL.md) with the requested scope and the exact file set or diff. Verify each finding against the current files and fix confirmed in-scope issues. Rerun affected checks and repeat review after fixes. If independent review is unavailable, report the gap and the checks you completed.
5. Hand off the changes, the review result, validation evidence, and remaining limits. Distinguish synthetic checks from live behavior.
