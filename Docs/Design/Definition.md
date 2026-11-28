# Private WhatsApp group assistant

**Status:** Proposed. No runtime implementation exists.

## Goal

Bring the Meta AI-style experience back to one existing private WhatsApp group. Members should be able to ask questions, request images, and look up current information without leaving the group. The bot should have no incremental API cost during normal small-group use. The idea grew out of an interest in Luna Light, and the free-tier model should be chosen for how well it serves the group.

## Group experience

| Interaction | Expected result |
| --- | --- |
| `@examplebot Por que o céu é azul?` | Answers in the language of the request and quotes the triggering message. Use Brazilian Portuguese for command help and errors. |
| `@examplebot /imagem um gato astronauta em Marte` | Generates one image and posts it as image media in reply. |
| `@examplebot O que tem nesta imagem?` while attaching or replying to an image | Interprets the explicitly selected image and quotes the request. |
| `@examplebot /pesquisar quais foram as notícias de hoje sobre o tema?` | Retrieves public web results and replies with a summary and source links. If search fails or yields no usable sources, it says so. |
| A follow-up mentioning the bot and quoting its prior reply | Uses bounded context from that bot exchange so a short follow-up can make sense. |

Set `BOT_MENTION` in the ignored local `.env` or the deployment environment. It is a required text alias with a leading `@`, independent of the WhatsApp account's name or native mentions. Match the complete first token in the message or image caption without regard to case, including in replies. See the [public configuration example](../../.env.example) for the format. `/imagem` and `/pesquisar` are proposed commands.

Along with the current request, accept one explicitly selected quote or image from an opted-in author. For a quoted bot reply, resolve it by message ID to recent turns in a still-active bot exchange whose contributing authors remain opted in. Use no other group conversation as context.

## Scope and data boundaries

- The group is identified by one configured WhatsApp group ID. Before downloading media, saving context, or contacting an API, verify that the message is new, is in that group, explicitly invokes the bot, and is from an opted-in participant. Ignore direct messages, messages from other groups, own messages, and historical sync events. The operator can revoke participant access.
- Before enrolling participants, explain which outside services process prompts, images, and public search queries and how to opt out. Keep contact metadata, WhatsApp identifiers, and conversation outside the allowed context out of provider payloads. Use the explicit `/pesquisar` query text alone for search. Reject detected private or sensitive information before the search call and ask for a public query. Image generation receives only its prompt.
- An opt-out stops processing that member's requests, removes their locally retained context, and invalidates dependent exchanges for future lookups. A follow-up quoting a bot reply from an expired or invalidated exchange can proceed only as a new request, without the quoted text or that exchange's history.
- Keep only short-lived context for active bot exchanges. Expire message content and retain just the minimum operational state needed for session recovery, access, deduplication, and quotas. Limit metrics and logs to operational data. Exact limits and retention are implementation decisions to document before live use.
- The first release serves the one group on demand. Account management inside WhatsApp, public access, scheduled messages, and group moderation are outside v1.

## Acceptance criteria

- An opted-in member can exercise the four capabilities and quote a recent bot reply for a follow-up. A search response includes links from the retrieved results.
- Changing `BOT_MENTION` and restarting changes the accepted alias. Missing or invalid configuration prevents startup. A different alias, a longer token sharing the same prefix, or a matching alias later in a message produces zero provider calls and zero replies.
- Messages in other groups, DMs, unaddressed messages, events from the bot, and messages from participants who have opted out produce zero provider calls and zero replies. A quote from a non-consenting author or a bot reply derived from a revoked participant's content contributes no context. A search query flagged as private or sensitive produces zero search calls.
- Duplicate deliveries and reconnects create at most one bot reply per accepted request. A process restart preserves the linked-device session and usage counters.
- A quota limit or provider outage produces a brief Portuguese status message while the connection remains operational. The bot never falls back to paid usage automatically.
- First verify these behaviors locally with synthetic events and mocked boundaries. Then validate the actual connection, replies, media, search, reconnect, and effective quota behavior in a dedicated test group before adding the bot to the intended group.
