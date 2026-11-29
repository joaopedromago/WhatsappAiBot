# WhatsApp AI Bot

An AI assistant designed for one existing private WhatsApp group. Members who opt in will be able to ask questions, create or interpret images, and search the web without leaving the group.

**Project status:** Design and documentation. The bot runtime is still pending.

## Planned interactions

| Example | Expected reply |
| --- | --- |
| `@examplebot Why is the sky blue?` | A text answer that quotes the original request. |
| `@examplebot Create an image of an astronaut cat on Mars` | One generated image. |
| `@examplebot What is in this image?` with an attached image | An explanation of the selected image. |
| `@examplebot Search why dogs aren't insects` | A web summary with source links. |

Start with the alias configured through `BOT_MENTION` in the local `.env`, then write the request in plain English. Follow-up questions about text or images can use short-lived context from the same exchange when a member quotes a recent bot reply. Web searches use the public query in the current request. The bot serves opted-in members of the configured group and replies in English. [Product definition](Docs/Design/Definition.md) · [Configuration example](.env.example)

## Architecture and infrastructure

```mermaid
flowchart TB
    accTitle: Planned WhatsApp AI Bot architecture
    accDescr: A dedicated WhatsApp account links to a worker on an Oracle Cloud Always Free VM. The worker checks access and uses one OpenAI project for text, vision, image generation, and web search. GitHub Actions tests the worker image and transfers it directly to the VM.

    Group["WhatsApp<br/>One private group"] <-->|"Messages and replies"| Baileys
    Phone["Dedicated bot account on a phone"] -.->|"Linked-device pairing"| Baileys

    subgraph Oracle["Oracle Cloud Always Free A1 VM"]
        Baileys["Baileys<br/>Linked-device WebSocket"] <--> Bot["Node.js and TypeScript worker<br/>Access, context, quotas, and routing"]
        Bot <--> Volume["OCI block volume<br/>SQLite and WhatsApp session"]
    end

    subgraph OpenAI["OpenAI API project"]
        Responses["Responses API<br/>Text, vision, and built-in web search"]
        Images["Images API<br/>Configured GPT Image model"]
    end
    Bot <-->|"Prompts, selected images, or public search queries"| Responses
    Bot <-->|"Image prompts and generated images"| Images

    subgraph Release["Release workflow from protected main"]
        Actions["GitHub Actions<br/>Build and test the selected commit"] --> Artifact["Tested Linux ARM64 image archive"]
        Artifact --> Deploy["Protected deploy job"]
    end
    Deploy -.->|"Direct SSH transfer to the VM"| Bot
```

- **WhatsApp.** The dedicated account is paired from the phone's **Linked devices** screen. Baileys is an unofficial integration that maintains the live connection and sends replies to the same group. The worker checks the group, member opt-in, and `BOT_MENTION` before fetching media or calling a provider.
- **AI and search.** The OpenAI Responses API handles text and image understanding. For explicit web searches, it uses OpenAI's built-in search tool and returns source links. The Images API uses GPT Image for generation. Both APIs use one OpenAI project and a shared spend budget.
- **Runtime and state.** Run one long-lived Docker container on one Oracle Cloud Always Free Ampere A1 VM. An attached OCI block volume holds the WhatsApp session and SQLite state, including deduplication and quota records. Eligible turns from the same bot exchange expire after 30 minutes. Keep runtime credentials, real identifiers, and group content out of the public repository and image archive.
- **Releases.** One manual GitHub Actions workflow runs from protected `main`. It resolves the latest `main` by default, or a supplied branch or full commit SHA, and builds and tests the selected commit with synthetic inputs. Test-only runs stop after checks. A separate job transfers the tested image archive directly to the Oracle VM over SSH, preserves the volume, and verifies readiness without sending a group message. Redeploy or roll back by commit SHA with compatible persisted state.

See the [provider and hosting decision](Docs/Design/Providers.md) for the rationale, the [release workflow design](Docs/Design/Definition.md#test-deploy-and-redeploy) for testing and deployment, and the [documentation index](Docs/README.md) for the backlog and project history.
