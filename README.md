# WhatsApp AI Bot

An AI assistant designed for one existing private WhatsApp group. Members who opt in will be able to ask questions, create or interpret images, and search the web without leaving the group.

**Project status:** Design and documentation. The bot runtime is still pending.

## Planned interactions

| Example | Expected reply |
| --- | --- |
| `@examplebot Por que o céu é azul?` | A text answer that quotes the original request. |
| `@examplebot /imagem um gato astronauta em Marte` | One generated image. |
| `@examplebot O que tem nesta imagem?` with an attached image | An explanation of the selected image. |
| `@examplebot /pesquisar o que é uma chuva de meteoros?` | A web summary with source links. |

The text alias is configurable through `BOT_MENTION` in the local `.env`. Follow-ups will use short-lived context from the same bot exchange when a member quotes a recent bot reply and starts the message with the alias. The design limits responses to opted-in members of the configured group. [Product definition](Docs/Design/Definition.md) · [Configuration example](.env.example)

## Proposed implementation

- One long-running Node.js process written in TypeScript, using Baileys to connect a dedicated WhatsApp account as a linked device. Baileys is an unofficial WhatsApp integration.
- Cloudflare Workers AI for text answers, image understanding, and image generation, with Tavily for web search. The design targets normal small-group use within free-tier quotas and disables automatic fallback to paid usage.
- SQLite for minimal operational state and durable local storage for the WhatsApp session. Keep credentials, real identifiers, and group content out of the public repository.

See the [provider and hosting decision](Docs/Design/Providers.md) for the rationale and the [documentation index](Docs/README.md) for requirements, the backlog, and project history.
