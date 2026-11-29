# WhatsApp Bot documentation

The project is at the definition stage. [AGENTS.md](../AGENTS.md) defines how to work on it.

## Index

| Document | Purpose |
| --- | --- |
| [Project README](../README.md) | Public overview, planned interactions, and architecture diagram. |
| [Product definition](Design/Definition.md) | Group scope, bot interactions, model configuration, release workflow, and acceptance criteria. |
| [Provider and hosting decision](Design/Providers.md) | OpenAI APIs and tools, costs, operating limits, and Oracle Always Free hosting. |
| [Environment example](../.env.example) | Synthetic WhatsApp alias and fields for conversational and image model settings. |
| [Backlog](TODOs.md) | Pending implementation and live validation. |
| [Daily history](History/) | Completed changes and their verification. |
| [$implementation](../.agents/skills/implementation/SKILL.md) | Making, verifying, and handing off a scoped change. |
| [$code-review](../.agents/skills/code-review/SKILL.md) | Fresh-context review and actionable findings. |

## Documentation rules

- Use `Design/` for product contracts and technical decisions. Put an implementation status at the top of each design document. Add and index `Systems/` documents as runtime systems ship and need a durable reference for behavior, ownership, configuration, or data.
- Keep rules in the document that owns them and link from related documents. Update affected docs in the same task as the implementation. Use present tense for verified current behavior and explicitly label design proposals and account-specific assumptions.
- Keep pending implementation and validation in `TODOs.md`. Remove an item once it is complete and update its owning contract and history.
- Record substantive completed code, configuration, and documentation changes in `History/YYYY-MM-DD.md` using the project date in `America/Sao_Paulo`. Keep one file per day, append entries under short headings, and preserve earlier entries. Record what changed, why, what was verified, and material limitations. Exclude conversation transcripts, personal data, credentials, and speculative work.
- Write all documentation for a public audience. Use synthetic examples and public reference links. Keep real group content and identifiers, personal details, and private source URLs in private working notes outside the repository.
