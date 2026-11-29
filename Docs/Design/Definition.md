# Private WhatsApp group assistant

**Status:** Proposed. No runtime implementation exists.

## Goal

Bring the Meta AI-style experience back to one existing private WhatsApp group. Members should be able to ask questions, request images, and look up current information without leaving the group. The operator selects the GPT and GPT Image models and covers text, vision, image generation, and web search through one OpenAI API project.

## Group experience

| Interaction | Expected result |
| --- | --- |
| `@examplebot Why is the sky blue?` | Answers in English and quotes the triggering message. |
| `@examplebot Create an image of an astronaut cat on Mars` | Generates one image through the OpenAI Images API and posts it as image media in reply. |
| `@examplebot What is in this image?` while attaching or replying to an image | Interprets the explicitly selected image and quotes the request. |
| `@examplebot Search why dogs aren't insects` | Uses OpenAI web search and replies with a summary and clickable source links. If search fails or returns no usable citations, it says so. |
| A follow-up question about text or an image that starts with the alias and quotes a prior bot reply | Uses eligible turns from that bot exchange within the previous 30 minutes. |

Set `BOT_MENTION` in the ignored local `.env` or the deployment environment. It is a required text alias with a leading `@`, independent of the WhatsApp account's name or native mentions. Match the complete first token in the message or image caption without regard to case, including in replies. Interpret the following text as a plain-language request. Use the image or search tool for an explicit request to generate an image or search the web. Ask for clarification when the requested tool is ambiguous. Ordinary questions use a text reply. Write replies, help, and errors in English. [Public configuration example](../../.env.example)

For text replies and image understanding, accept one explicitly selected quote or image from an opted-in author. For a quoted bot reply from the last 30 minutes, resolve it by message ID to an active bot exchange whose contributing authors remain opted in. Include every eligible turn from that exchange in the rolling 30 minutes before the current request. If the eligible context exceeds the configured input budget, ask the member to start a new exchange. Web search and image generation use the subject or prompt explicitly given in the current invocation.

## Model configuration

Read a single conversational model and its reasoning effort at startup from `BOT_MODEL` and `BOT_REASONING_EFFORT` in the ignored `.env` or protected deployment configuration. The selected model and effort must support text, image understanding, and built-in web search together. Read the separately configured `BOT_IMAGE_MODEL` for image generation. Use the same OpenAI project and budget for both. Model changes require an operator to update the configuration and restart the process. Group messages cannot select a model or trigger a switch. [Provider decision](Providers.md)

## Scope and data boundaries

- The group is identified by one configured WhatsApp group ID. Before downloading media, saving context, or contacting an API, verify that the message is new, is in that group, explicitly invokes the bot, and is from an opted-in participant. Ignore direct messages, messages from other groups, own messages, and historical sync events. The operator can revoke participant access.
- Before enrolling participants, explain how OpenAI processes prompts, images, and public search queries and how to opt out. Keep contact metadata, WhatsApp identifiers, and conversation outside the allowed context out of provider payloads. For a search, pass the explicit public query as the only user content. Screen it before sending and ask for a public query if private or sensitive information is detected. Image generation receives only its explicit prompt.
- An opt-out stops processing that member's requests, removes their locally retained context, and invalidates dependent exchanges for future lookups. A follow-up quoting an expired bot reply or a reply from an invalidated exchange can proceed only as a new request, without the quoted text or that exchange's history.
- Expire active exchange content after 30 minutes per turn and retain just the minimum operational state needed for session recovery, access, deduplication, and quotas. Limit metrics and logs to operational data. Set operational retention limits before live use.
- The first release serves the one group on demand. Account management inside WhatsApp, public access, scheduled messages, and group moderation are outside v1.

## Test, deploy, and redeploy

Use one manually dispatched GitHub Actions workflow defined and dispatched from `main`. Pass the optional `revision` input to choose the source being tested and deployed. A blank input resolves the current tip of `main` at the start of the run. Explicit inputs accept a branch name in this repository or a full commit SHA. Resolve the revision once to a commit, then use that exact commit for tests, build, and deployment. Reject unknown revisions with a clear error. [GitHub manual workflows](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

1. Build a Linux ARM64 Docker image for the resolved SHA on a standard GitHub-hosted runner and run automated checks with synthetic fixtures and mocked providers. With `test_only` enabled, finish after checks. A failed check stops deployment. Export the tested image as a short-lived GitHub Actions artifact with its SHA and checksum, within the included artifact storage. Signed-in readers of this public repository can download workflow artifacts. Keep the build context, image layers, and artifacts limited to public inputs. [Docker image save](https://docs.docker.com/reference/cli/docker/image/save/) · [GitHub artifact access](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts) · [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
2. Use a separate job with credentials in a GitHub environment restricted to the protected `main` workflow ref. Keep deployment credentials out of build and test jobs. The release operator selects trusted source code for deployments. The credentialed job uses the release steps from `main` and treats the selected build as an artifact to transfer. Send the archive directly to the Oracle VM over SSH with host-key verification and verify the received archive against the build checksum before loading it. Run one container with the host's runtime configuration. Serialize host releases and require the persistent volume to be mounted before starting the worker. [GitHub deployment environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) · [Docker image load](https://docs.docker.com/reference/cli/docker/image/load/)
3. Verify that the new process is ready on the selected SHA without sending a real group message. Report the running SHA and verification result in the run summary. To redeploy or roll back, dispatch the same workflow with the desired commit SHA to build, test, and deploy that revision. A rollback requires compatibility with the persisted state.

## Acceptance criteria

- An opted-in member can request text, vision, image generation, and search in plain English. An explicit search request with a common typo such as `serch` still works. Requests with ambiguous tool intent ask for clarification without calling a tool. Successful search replies use clickable inline citations from the provider response.
- Changing `BOT_MENTION` and restarting changes the accepted alias. Missing or invalid configuration prevents startup. A different alias, a longer token sharing the same prefix, or a matching alias later in a message produces zero provider calls and zero replies.
- All conversational requests use the one configured model and effort. Validate both settings before enabling outbound traffic. Failure or quota exhaustion never switches models automatically.
- An accepted image-generation request sends the explicit prompt to the configured GPT Image model, posts one image, and counts toward the shared OpenAI budget and image quota. A quota rejection makes no image API call.
- A text or image-understanding follow-up carries all eligible turns within the 30-minute window, including exchanges with many turns. Expired turns are excluded and over-budget context prompts a fresh exchange.
- Messages in other groups, DMs, unaddressed messages, events from the bot, and messages from participants who have opted out produce zero provider calls and zero replies. A quote from a non-consenting author or a bot reply derived from a revoked participant's content contributes no context. A search query flagged as private or sensitive produces zero search calls.
- Duplicate deliveries and reconnects create at most one bot reply per accepted request. A process restart preserves the linked-device session and usage counters.
- A quota limit or provider outage produces a brief English status message while the connection remains operational. The bot never changes provider or billing settings automatically.
- First verify these behaviors locally with synthetic events and mocked boundaries. Then validate the actual connection, replies, media, search, reconnect, and effective quota behavior in a dedicated test group before adding the bot to the intended group.
- Verify blank input, branch selection, exact SHA selection, invalid revisions, test-only runs, and a redeploy of the same SHA. Verify that the transferred image matches the tested ARM64 artifact, a workflow dispatched from another branch cannot access deployment credentials, and releases preserve the session and SQLite state.
