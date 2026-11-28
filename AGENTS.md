# WhatsApp Bot agent instructions

## Project context and documentation

- Start with the [documentation index](Docs/README.md). Read the [product definition](Docs/Design/Definition.md) before changing bot behavior and the [provider decision](Docs/Design/Providers.md) before changing models, search, hosting, quotas, or data flows.
- Search `Docs/` with `rg` for the affected feature and inspect its owning code when it exists. Follow `~/.codex/RTK.md` for supported commands and use `rtk log` for redundant output. Use the original command when RTK lacks support or exact output matters.
- For library, API, CLI, or cloud-service questions, use Context7. Resolve the library ID first unless an exact ID was supplied, then query the relevant concept. Verify pricing, limits, and data terms from current provider sources.
- Update affected contracts, the docs index, and the dated history in the same task. Keep backlog items in [TODOs](Docs/TODOs.md). Distinguish requirements, design decisions, implemented behavior, and verified live behavior.

## Implementation and review

- Use the project-local [$implementation](.agents/skills/implementation/SKILL.md) skill for changes to project files, configuration, or documentation. Use [$code-review](.agents/skills/code-review/SKILL.md) for a read-only review and at implementation handoff. Advice and investigation that leave project files untouched can use their own workflow.
- Preserve unrelated changes and scope edits and review to the current task. Test meaningful contracts, invariants, and plausible regressions. For documentation-only work, verify paths, links, and internal consistency.
- This repository is public. Use synthetic data in docs, examples, fixtures, screenshots, history, commits, issues, and PRs. Keep personal names, phone numbers, private links, group and member IDs, prompts, messages, media, credentials, and session state out of repository material. Review outgoing diffs and attachments before publishing. Use a public handle and a GitHub noreply address for commit metadata.
- Treat WhatsApp linking, real group messages, production changes, and paid API usage as external effects. Use synthetic fixtures and mocked providers for routine validation. Keep runtime state and credentials in ignored local paths or protected deployment storage.
- Report what changed, the review outcome, checks actually run, and material limitations. Distinguish local checks from account or live integration evidence.
