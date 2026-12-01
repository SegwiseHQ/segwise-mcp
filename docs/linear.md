# Segwise for Linear Agent

Analyze creative performance and generate static or video ads with Segwise in Linear Agent. Compare campaign results and tracked competitor ads, turn findings into creative briefs and Linear issue drafts, then review a plan before generating your next ad.

Segwise supplies analytics, recommendations, and user-approved static and video ad generation through its hosted MCP server. Linear Agent can also show a proposed change to your Segwise brand context. Saving the proposal updates the brand page for the selected organization or app. Video edits create new versions in the same project. Linear issue creation and campaign management use their own tools.

## Requirements

- A Linear workspace with Linear Agent and MCP connectors enabled by an administrator.
- A Segwise account with access to an eligible organization. Analytics requires connected data; video creation requires video access for that organization.
- Sufficient organization generation tokens for any paid generation you approve.
- Permission to connect Segwise in your Linear workspace.

## Add Segwise to your workspace

A Linear workspace administrator completes these steps:

1. Open **Settings → Administration → MCP connectors**.
2. Enable connectors if your workspace policy permits them.
3. If your workspace restricts connectors, keep **Manage connectors** set to **Only connectors in directory**.
4. Select **Add connector**, enter `https://mcp.segwise.ai/mcp`, and choose the custom URL option.
5. Leave the authentication method set to **Automatic** and add the connector.

Adding a directory entry does not connect a person's Segwise account. Each person completes the sign-in below.

## Connect your account

1. Open **Settings → Personal → Agent personalization**.
2. Under **MCP connectors**, choose **Add connector → Segwise**.
3. Sign in with your Segwise account and review the MCP grant before approving it.
4. Return to Linear and confirm that Segwise is connected.
5. Ask Linear Agent: **"List the Segwise organizations I can access."** If multiple organizations are available, choose the organization by name.

The connection uses OAuth 2.1 with PKCE. The existing `segwise:analytics:query` grant covers analytics, saved report operations, custom tags, brand edits, and video and static generation. The scope name does not mean the connection is restricted to analytics. Each workflow respects your Segwise account permissions and feature availability.

Static generation, video renders, edits and full-quality exports can spend organization tokens. For video, show the written storyboard, any upfront illustration charge and the applicable estimate. Wait for a person’s **Make draft**, **Make full video** or **Apply edit** reply before relaying it. Leave paid choices pending in unattended tasks. For a brand change, Linear Agent must wait for a person to review the preview and supply the exact Save reply before relaying it to Segwise. An unattended task should leave the proposal pending.

## Explore ads and manage creative context

- **Analyze performance:** compare spend, CTR, CPI, CPA, ROAS, revenue, and lifetime value where your data supports them. Break results down by app, network, campaign, creative, or tag, and preview the ads behind the findings.
- **Research competitors:** explore ads already tracked in Segwise, open available previews or clips, and compare their hooks, formats, and messaging with yours. This uses Segwise's stored catalog, not a live public-web search or competitors' private performance data.
- **Work with reports:** summarize saved Segwise reports, explicitly request a new report, or update one you have permission to edit. Creating or updating a report saves changes in Segwise.
- **Define custom tags:** describe a creative pattern to track, answer Segwise's clarifying questions, and confirm each step. The assistant must relay your actual replies in the same conversation.
- **Update brand context:** review proposed changes to guidelines, tone of voice, and reference images for the organization or a selected app. Saving can replace or remove stored entries. Review the complete preview before replying **Save**.

To turn these findings into Linear work, ask Linear Agent to draft an issue, brief, or project update. Segwise provides the context; Linear Agent uses Linear's own tools to create or update Linear records when requested.

## Try a workflow

> Use Segwise to identify creatives showing signs of fatigue over the last seven complete days. Summarize the evidence and draft a creative-refresh experiment in this chat. Do not create or update any Linear records.

You can also ask:

- "Compare the performance of our top creatives last week and draft a weekly project update."
- "Which hooks and formats perform best for my app? Use the findings to draft a brief for our next creative experiment."
- "Use the Segwise findings from this conversation to suggest the success metrics for this experiment."

Review the proposed work before asking Linear Agent to create or update issues. Answers depend on the data available to your Segwise organization.

To select a reference, ask “Show my uploaded images” and choose a numbered result. In a video-enabled organization, you can also find and select your uploaded videos. These files must already be in your Segwise uploads. A file attached to a Linear issue is not automatically transferred to Segwise; local uploads require a client capable of performing the [reference upload flow](../README.md#attach-references).

To create static ads from the findings, ask Linear Agent to plan the images in this conversation. Review the concepts, sizes, and token estimate, then request edits or reply **Generate these**. Linear Agent forwards your reply, polls the resulting job, and shows the image links. If polling stops, resume the same job. For an expired job, ask for your existing static results in this conversation before considering another generation.

For a video, select reference images or footage from your Segwise uploads, brainstorm concepts and revise the free written storyboard. Choosing a draft or full video approves its render and the displayed upfront illustration charge. Segwise refunds that charge when it bills a paid video. Ask for **video status** to get the finished version. For a change such as “Shorten the caption at 0:04,” review the edit estimate and reply **Apply edit**. To export a particular draft, review the export estimate and reply **Make full video**. If polling is interrupted, retrieve the existing job or ask for video status in the same conversation.

For example:

> Use my uploaded product photos to plan three static ads. Show the concepts, copy, sizes, references, and token estimate. Wait for my confirmation before generating.

> Turn my uploaded demo footage into a 15-second video concept. Show the written storyboard, any illustration charge, and the draft/full estimates. Wait for my choice before rendering.

Open generated media using the returned image and video links. Preview rendering depends on the client; a link remains available when an inline preview is not supported.

## Analysis timing and follow-ups

Use one Segwise conversation for each Linear chat and organization. Omit `conversation_id` on the first question and reuse the returned handle even when the topic changes or you resume that chat. A separate Linear chat starts with a fresh handle on its first query.

Wait for the first start response before submitting a second question. If the latest job in the conversation is still running, pass its ID as `after_job_id` to queue the next question. Each start returns a new `job_id`. Poll each question’s own ID until it completes or fails, respecting its polling delay and deadline.

If the assistant stops before completion, ask it to retrieve the existing Segwise query result rather than start the same analysis again. Jobs are temporary and may expire or be interrupted by a server restart.

## Connection troubleshooting

- **Segwise is missing from the connector picker:** ask your Linear administrator to add it to the workspace connector directory.
- **OAuth registration or redirect rejection:** contact Segwise with the client name and error. Linear's displayed OAuth callback is `https://linear.app/connect/mcp/callback`; Segwise's allowed-client policy must permit it. Do not share authorization codes, access tokens, or client secrets.
- **No eligible organizations:** check that you used the correct Segwise account and have MCP access.
- **Expired sign-in:** reconnect Segwise through Linear's connector settings.

See the [OAuth guide](oauth.md) for discovery details and [Linear's MCP connection documentation](https://linear.app/docs/connect-mcp-servers) for workspace controls.

## Data and support

Questions and results are exchanged between Linear and Segwise under the connected user's permissions. Starting an analysis creates a temporary query job and may save conversation history. Linear's and Segwise's data policies apply.

Contact [shobhit@segwise.ai](mailto:shobhit@segwise.ai) for this integration, or use your existing Segwise support channel. Keep customer data and credentials out of public GitHub issues.

[Segwise Privacy Policy](https://segwise.ai/privacy-policy) · [Segwise Terms](https://segwise.ai/tos)
