# Backlog

1. Verify the selected OpenAI models, web search tool support, project billing or credits, and any required organization verification for GPT Image. Smoke-test English intent routing and replies, vision, GPT Image output bytes, and clickable search citations with synthetic inputs. Record actual usage and set input, image, spend, and retention limits.
2. Build the Node.js and TypeScript bot with the explicit group and participant gates, bounded thread context, quota enforcement, and durable session and message handling from the [product definition](Design/Definition.md).
3. Validate the [acceptance criteria](Design/Definition.md#acceptance-criteria) locally and in a dedicated WhatsApp test group. Document the session reconnect and recovery behavior as implemented.
4. Provision the Oracle Always Free A1 VM and its block volume. Verify the single [test and deployment workflow](Design/Definition.md#test-deploy-and-redeploy), direct ARM64 image transfer, automatic restart, and volume recovery before using live group state.
5. Disclose provider data handling to the intended group before enrolling members. Confirm outbound messages and account costs during the first authorized rollout.
