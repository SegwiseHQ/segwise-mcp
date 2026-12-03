# Segwise MCP

Connect your AI assistant to [Segwise](https://segwise.ai) to analyze advertising performance and generate static and video ads from plans you approve.

[See how Segwise compares ad hooks and applies brand guidance to a new creative](https://segwise.ai/features/mcp/walkthrough). Before connecting your account, give your agent the [Markdown walkthrough](https://segwise.ai/features/mcp/walkthrough.md) and ask it to calculate which hook had the highest ROAS in the sample data.

- **Server URL:** `https://mcp.segwise.ai/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 with PKCE; sign in with your Segwise account.

This is the public overview, setup guide, and directory metadata for Segwise's hosted MCP service. The service implementation is maintained separately. Connect to the hosted URL; there is no server package to install or deploy from this repository.

## What you can do

- Compare performance across apps, campaigns, ad networks, creatives, and creative tags.
- Analyze spend, impressions, clicks, installs, CTR, CVR, CPI, CPA, ROAS, revenue, and LTV, where available in your connected data.
- Identify strong, declining, or fatigued creatives.
- Understand which hooks, calls to action, visuals, themes, and formats contribute to performance.
- Ask follow-up questions, retrieve existing Segwise creative suggestions, and get recommendations on what to scale, refresh, or test.
- Save a new dashboard report or update a report you can edit in the dashboard.
- Create custom AI tags through a guided conversation, reviewing and confirming each step.
- Review and save changes to your organization's or an individual app's brand context, including creative rules, tone of voice, and brand images.

Ask for static ads in the same conversation as your analysis. Segwise shows a plan with the concepts, copy, references, sizes, and estimated generation tokens. Request changes or reply **Generate these** to approve the displayed plan. The estimate is the number of concepts multiplied by your organization's static-image rate. Three concepts in four sizes each produce twelve files. If all three concepts render successfully, you pay for three concepts. Additional sizes and failed renders carry no generation charge. The assistant polls the confirmation job and returns links to the finished images. If polling is interrupted, resume with the same job ID. If it has expired, ask for existing static results in the same conversation. Never resend a confirmation automatically.

Saving a brand proposal updates the brand page in Segwise. Static and video generation produce creative assets. Editing a video creates a new draft or full-quality version in its project. Campaign launches and budget changes are separate dashboard actions. Starting a query creates a temporary job and may save conversation history.

### Create and edit a video

In an organization with chat video enabled, attach your product images or footage and ask for concepts. For example, “Use my screen recording to brainstorm two hooks for a 15-second ad.” Pick a direction or ask for revisions. Segwise shows the written storyboard, shot timings, copy, references, and separate estimates for a 480p draft and a 1080p full video. Brainstorming and reviewing the written storyboard are free. Before you choose a render, Segwise shows the upfront charge for the first illustrated storyboard and the net cost of each video option. Segwise refunds the storyboard charge when it bills a paid draft or full video.

Reply **Make draft** or **Make full video** to approve both the illustrated storyboard charge and the selected render. Ask for the video’s status in the same conversation to get the finished link. To change a storyboard, describe the shots or copy to revise. To edit a video created here, give the timestamp and requested change, such as “At 0:04, change the caption to Try it today.” Review the edit estimate and reply **Apply edit** to send it to the video’s editor. You can also ask to export a specific draft at full quality and review its estimate before confirming.

### Attach references

Any client can ask **“Show my uploaded images”** or **“Find my bottle photos.”** Segwise lists your own image uploads in the selected organization, newest first, with filenames and thumbnail links. Ask for more or select by number: **“Use image 2 as the product and image 4 as the style.”** The priced plan lists the references for each concept.

Clients that can read a selected local file and make an HTTPS PUT can upload a PNG, JPEG, or WebP image up to 50 MiB. For video projects they can also upload MP4, MOV, or WebM footage up to 200 MiB. Each file becomes a personal chat upload in the selected organization. In a video-enabled conversation, ask “Find my uploaded demo videos” and select a result to use as footage. Saving it to the brand kit is a separate action.

1. Call `start_segwise_query` with the filename, exact byte count, and MIME type in `reference_upload`. Poll its `job_id` with `get_segwise_query`.
2. Read the ticket from `result.reference_upload`. PUT the original file bytes to `upload_url` before the ticket’s `expires_at` time, using the returned headers. Send no Segwise credentials or cookies, do not follow redirects, and keep the signed URL out of the chat text.
3. After a successful PUT, send the `upload_id` in `reference_upload_ids` with the video or static request. Keep the same organization and conversation. Segwise finalizes the upload, checks ownership, and presents the plan for approval. Use up to ten selected IDs per request.

Example tool arguments for the two starts:

```json
{"question":"Prepare my bottle photo for upload.","reference_upload":{"file_name":"bottle.png","content_type":"image/png","size_bytes":48217}}
```

```json
{"organization_id":"<same organization>","conversation_id":"<same conversation>","question":"Use my bottle photo as the product in one square ad.","reference_upload_ids":["<upload_id from the ticket>"]}
```

A host that cannot transfer a local file can still browse and select existing uploads. Uploading, browsing, and selecting references are free planning steps.

## Before you connect

You need a Segwise account with access to an eligible organization, connected analytics data, and an MCP client that supports Streamable HTTP and OAuth. Availability depends on your organization's access and your client's policies. Contact your Segwise representative if access needs to be enabled.

## Connect your assistant

Add the server using one of the examples below and complete the browser sign-in with your own Segwise account. The requested `segwise:analytics:query` grant covers analytics, saved report operations, brand edits, and video and static ad generation for eligible organizations. Generation can spend organization tokens after you approve a priced plan. The client discovers the OAuth settings automatically.

### Claude Code

```sh
claude mcp add --transport http segwise https://mcp.segwise.ai/mcp
```

Open Claude Code, run `/mcp`, select Segwise, and follow the authentication prompt. The command adds the server for the current project by default; add `--scope user` to make it available across your projects.

For a shared project configuration, merge [examples/claude-code.json](examples/claude-code.json) into your project's `.mcp.json`.

[Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)

### Codex

```sh
codex mcp add segwise --url https://mcp.segwise.ai/mcp
codex mcp login segwise
```

Complete sign-in in the browser. Alternatively, merge [examples/codex.toml](examples/codex.toml) into `~/.codex/config.toml`, then run the login command. Start a new session after changing the configuration.

[Codex MCP documentation](https://developers.openai.com/codex/mcp)

### Cursor

Merge this entry into `.cursor/mcp.json` for your project, or `~/.cursor/mcp.json` for all projects:

```json
{
  "mcpServers": {
    "segwise": {
      "url": "https://mcp.segwise.ai/mcp"
    }
  }
}
```

Open Cursor's MCP settings and complete the Segwise sign-in prompt. A copyable configuration is available in [examples/cursor.json](examples/cursor.json).

[Cursor MCP documentation](https://cursor.com/docs/mcp)

### VS Code

1. Run **MCP: Add Server** from the Command Palette.
2. Choose **HTTP** and enter `https://mcp.segwise.ai/mcp`.
3. Use `segwise` as the server name and choose your configuration destination.
4. Complete the trust and OAuth prompts, then enable the tools in your agent session.

[VS Code MCP documentation](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

### Linear Agent

Add Segwise to your Linear workspace's MCP connector directory, then connect your Segwise account through **Agent personalization**. Use the resulting analytics to draft creative experiments, briefs, and project updates with Linear Agent.

[Linear Agent setup guide](docs/linear.md)

### Grok Build

This repository includes a Grok Build plugin with one hosted HTTP MCP server, configured in [.mcp.json](.mcp.json), and metadata in [.grok-plugin/plugin.json](.grok-plugin/plugin.json). It contains no executable scripts, hooks, bundled dependencies, or local server process.

For direct MCP setup:

```sh
grok mcp add --transport http segwise https://mcp.segwise.ai/mcp
```

Open `/mcps`, select Segwise, and press `i` to complete OAuth sign-in. Ask Grok to list your Segwise organizations before starting an analysis. Use either direct MCP setup or the plugin to avoid configuring the same server twice.

See the [Grok Build plugin guide](docs/grok-build.md) for installation from a checkout, verification steps, and marketplace status. This integration targets the Grok Build terminal client; a marketplace submission does not publish a connector in the Grok web app.

### Other MCP clients

Add a remote Streamable HTTP server with the URL above and choose OAuth authentication. Use your client's sign-in flow. See the [OAuth setup guide](docs/oauth.md) for discovery URLs, the requested scope, and troubleshooting.

These examples follow each client's documented configuration format. Client versions, administrator policies, and OAuth client registration can affect connection availability.

## Try it

First ask: **"List the Segwise organizations I can access."** Then select an organization and ask a question such as:

- "Which creatives had the best ROAS last week? Include spend and explain the trade-offs."
- "Which hooks and calls to action perform best on Meta for my app?"
- "Which creatives are showing fatigue, and what should we test next?"
- "Compare CPA and revenue across my apps for the last 30 days."

The available answers depend on the data connected to the selected organization. Stored creative suggestions cover the whole organization. For recommendations about a specific app, ask for an analysis of that app’s performance.

## Available tools

| Tool | Purpose |
| --- | --- |
| `list_segwise_organizations` | Lists the eligible organizations your signed-in account can access. |
| `start_segwise_query` | Starts a job and returns its `organization_id`, `conversation_id`, and `job_id`. To queue another question in the same conversation, set `after_job_id` to its latest running `job_id`. For analytics, use optional date and app filters and omit `operation` or set it to `analyze`. Omit it for brand edits and video or static ad requests. For an explicit request to save or edit a dashboard report, use `create_report` or `update_report` according to your dashboard permissions. |
| `get_segwise_query` | Polls the supplied `job_id`. While a follow-up is queued, its status is `running` and `waiting_for_job_id` identifies the preceding job. |

For static ads, omit `operation`. Send the request, revisions, and the user’s actual confirmation as separate `question` values to `start_segwise_query`, preserving the `organization_id`, `conversation_id`, and app selection. For example:

```json
{"organization_id":"<same organization>","conversation_id":"<same conversation>","question":"Generate these"}
```

Each turn returns its own `job_id`. Poll that ID with `get_segwise_query`. On a completed planning turn, `result.answer` is Markdown containing the concepts, copy, sizes, references, and estimated tokens. Display it before accepting confirmation. On a confirmation turn, the same field contains a link or status per image and size. If any images are still rendering, ask for their status in the same conversation.

Queries can take several minutes. Your assistant should keep polling the same `job_id` while its status is `running`, respect `poll_after_seconds` and `execution_deadline`, and avoid duplicate starts. Polling does not extend the execution deadline. A completed result includes the answer and may include citations and a data timestamp. Query jobs are temporary and can expire or be interrupted by a service restart.

Questions about the same organization in one assistant chat share a Segwise conversation. For example, you can ask about brand context, connected ad networks, and your token balance. All three questions belong in the same dashboard chat. A new assistant chat starts a separate conversation, even if you open it immediately.

If your account has access to several organizations, choose one by name before starting. On the first query for that organization in this chat, omit `conversation_id` and `after_job_id`. Wait for the start response and reuse its `conversation_id` on every subsequent query for the same organization, including after a pause or a topic change. When returning to an organization, use its earlier handle. Give delegated agents the same IDs.

If the latest job in the conversation is still running, pass its ID as `after_job_id` to queue the next question. Poll the new question’s **own** `job_id` until it completes or fails. If the preceding job fails, the queued question also reports `failed` without running. Separate chats can run at the same time.

An expired or missing `after_job_id` is rejected when starting a follow-up. If you already received a follow-up `job_id`, poll that ID directly. If the follow-up itself expires or a server restart clears the jobs, polling it returns a job-not-found error. Stop polling and check the preceding task’s outcome. Once you have its answer and the task is idle, you can submit the read-only follow-up in the same conversation with `after_job_id` omitted. If the preceding answer is missing, recover it or rerun the read-only analysis first. For a save or generation request, check the saved report, brand context, or generated assets before taking further action. Never replay an approval automatically.

For video generation, edits and exports, omit `operation` and keep the same organization, conversation and app selection. Show the full returned estimate, including any upfront storyboard charge. Wait for the person to choose **Make draft** or **Make full video** for a render, **Apply edit** for an edit, or **Make full video** to export a specific draft. Relay their actual reply verbatim in a separate `start_segwise_query` call. An unattended client leaves the offer pending. Never supply or resend a paid confirmation automatically. After interruption, retrieve the existing job or ask for **video status** in the same conversation.

### Edit brand context

Ask, for example, “For our whole organization, change our tone of voice from formal to conversational.” The assistant shows the additions, replacements, and removals for that scope. Segwise controls the conversation history setting on the hosted service. When history is disabled, brand proposals and saves are unavailable.

Review the preview. To save it, send `Save brand update <proposal ID>` with the ID shown in the preview as your next reply. The client must obtain your approval and relay that reply unchanged. Segwise checks the text the client sends against the latest proposal in the same organization and conversation. To revise the proposal, describe the change and review the new preview. If someone edited the section in the meantime, Segwise requires a fresh proposal.

## Data and access

OAuth authenticates your account. The connected client can use the same grant to submit a brand edit for an eligible organization you belong to. An app filter restricts the edit to the selected apps. For an organization-wide change, omit the app filter and confirm the organization scope during review. Demo workspaces are read-only.

For brand images, Segwise can fetch individual Google Drive or Dropbox files you share to prepare the preview. For a local file, open the Segwise upload link in the answer, attach the image, and return to the conversation. A Save reply adds the reviewed images to the named brand group. Your questions and results pass between your chosen client and Segwise, and Segwise may retain conversation history. The client's data policies also apply.

The plugin configures HTTPS requests to `https://mcp.segwise.ai/mcp` for MCP tool discovery and calls. OAuth discovery uses `https://mcp.segwise.ai/.well-known/oauth-protected-resource/mcp` and the issuer `https://auth.segwise.ai/oauth/2.1`; authorization, token exchange, and client registration use the endpoints advertised by that issuer. The required scope is `segwise:analytics:query`. Despite its name, this grant covers analytics and the supported write and generation workflows above. Approved generation can spend organization tokens. Grok manages each user's OAuth credentials; the package contains no API keys, tokens, client secrets, or environment-variable references. Optional reference transfers use the short-lived HTTPS storage URL returned for a user-selected file, with no Segwise credentials or cookies. Media results can include Segwise-hosted previews, playback URLs, and original ad-library links; brand proposals can import user-supplied Drive or Dropbox files. See the [OAuth guide](docs/oauth.md) for the exact discovery URLs and access requirements.

[Segwise Privacy Policy](https://segwise.ai/privacy-policy) · [Segwise Terms of Service](https://segwise.ai/tos)

## Directory listings

[server.json](server.json) describes the hosted endpoint using the official MCP Registry schema. [Directory listing details](docs/directory-listings.md) provide descriptions, authentication details, and public links for submission forms. Including this metadata does not mean a directory has approved or published a listing.

## Help

For account access or a customer-specific issue, use your existing Segwise support channel or the [Segwise Help Center](https://help.segwise.ai). For documentation corrections, [open an issue](https://github.com/SegwiseHQ/segwise-mcp/issues). Keep credentials and customer data out of public issues.

## License

The [MIT license](LICENSE) covers the plugin configuration, documentation, metadata, and examples in this repository. Access to the hosted Segwise service is governed by your Segwise agreement and the service terms linked above.
