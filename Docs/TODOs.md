# Backlog

1. Verify Workers Free and Tavily Researcher account access. Smoke-test Portuguese responses, vision, generated image bytes, and source links with synthetic inputs. Record actual usage and set initial request and retention limits.
2. Build the Node.js and TypeScript bot with the explicit group and participant gates, bounded thread context, quota enforcement, and durable session and message handling from the [product definition](Design/Definition.md).
3. Validate the [acceptance criteria](Design/Definition.md#acceptance-criteria) locally and in a dedicated WhatsApp test group. Document the session reconnect and recovery behavior as implemented.
4. Choose a long-running host and disclose provider data handling to the intended group before enrolling members. Confirm outbound messages and account costs during the first authorized rollout.
