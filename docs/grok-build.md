# Segwise for Grok Build

The Segwise plugin connects Grok Build to the hosted Segwise MCP service for advertising analytics, saved reports, custom AI tags, brand context, and reviewed static and video ad creation.

Plugin package version `1.0.0` configures one hosted HTTP MCP connection. Grok manages sign-in for each user.

## Requirements

- Grok Build with HTTP MCP and OAuth support.
- A Segwise account with access to an eligible organization and the data needed for the request.
- Permission to install and trust the plugin under your organization's Grok policies.
- The relevant service features enabled: brand proposals and static generation require conversation history; video generation requires a video-enabled organization. Report writes follow dashboard permissions. Demo workspaces are read-only.

Each person signs into their own Segwise account through OAuth. Client registration and callback URLs remain subject to Segwise's authorization policy. No Segwise API key or local MCP server is required.

## Install from a checkout

From a checkout containing `.grok-plugin/plugin.json` and `.mcp.json`:

```sh
grok plugin validate .
grok plugin install . --trust
grok plugin enable segwise
```

Start a new Grok Build session, or reload plugins with `r` in `/plugins`. Open `/mcps`, select Segwise, and press `i` to sign in. Review the `segwise:analytics:query` grant: despite its name, it covers supported report writes, custom AI tags, brand changes, reference uploads, and approved generation as well as analytics.

The [xAI marketplace submission](https://github.com/xai-org/plugin-marketplace/pull/1906) is separate from installation from a checkout. The catalog entry pins a full commit SHA from `SegwiseHQ/segwise-mcp`; this guide does not claim marketplace approval or availability in the built-in catalog.

## Supported workflows

| Workflow | Behavior and user control |
| --- | --- |
| Analytics and creative suggestions | Compare performance, identify fatigue, and retrieve stored suggestions. Suggestions cover the organization; request analysis for app-specific recommendations. |
| Saved reports | Create or update a dashboard report only on an explicit request, within the user's report permissions. |
| Custom AI tags | Follow the guided conversation, show its questions and results, and wait for the user to confirm each step. |
| Brand context | Preview changes to organization or app rules, tone, and images. Save only after the user's explicit Save reply. Confirmed saves can replace or remove existing entries. |
| Static ads | Show concepts, copy, references, sizes, and estimated generation tokens. The user can revise the plan or approve it with **Generate these**. Return finished image links and failures. |
| Video creation | Brainstorm and revise the written storyboard, then show the upfront illustration charge and separate 480p draft and 1080p full-video estimates. Wait for **Make draft** or **Make full video**. |
| Video edits and exports | Show the proposed edit or draft export and its estimate. Wait for **Apply edit** or the user's full-video choice. An edit creates a new version in the existing project. |
| References and media | Browse personal image uploads, and footage in video-enabled conversations. A capable client can transfer a selected local file using a signed upload ticket. Results may include image previews, video posters, playback links, and separate competitor ad-library links. |

The service cannot launch campaigns or change campaign budgets. Starting a query creates a temporary job and may save conversation history.

### Approvals and charges

Display the complete returned proposal or priced plan before accepting a confirmation. Preserve the selected organization, app scope, and conversation. Relay the user's actual reply unchanged in a separate `start_segwise_query` call; never invent or automatically resend a confirmation. An unattended client must leave an offer pending.

Brand saves require `Save brand update <proposal ID>` for the current preview. If the proposal changes or becomes stale, show a fresh preview. For custom tags, omit `operation`, `app_names`, and `date_range`, then follow the questions and confirmations in the returned conversation.

Static plans price concepts at the organization's image rate. Additional sizes and failed renders carry no generation charge. Video brainstorming and written-storyboard review are free. **Make draft** or **Make full video** approves the displayed upfront illustration charge and selected render; Segwise refunds the storyboard charge when it bills a paid video. Edits and full-quality exports require their own estimate and user choice. Use the live returned estimates rather than fixed prices in this guide.

After an interrupted write or generation request, inspect the saved report, brand context, or existing generation status before further action. Recover existing static results or ask for video status in the same conversation. Never replay a paid or Save confirmation to recover a result.

### Conversations and queued questions

The tools are `list_segwise_organizations`, `start_segwise_query`, and `get_segwise_query`. For analytics, omit `operation` or use `analyze`. Use `create_report` or `update_report` only for an explicitly requested report write; omit it for brand, tag, and generation conversations.

Use one Segwise conversation per Grok chat and organization. Omit `conversation_id` and `after_job_id` on the first query for that organization. Wait for the start response, then reuse its `conversation_id` even after a pause or topic change. If you switch organizations and later return, reuse that organization's earlier ID in this chat. A new Grok chat starts a fresh conversation.

If the latest job in the conversation is still running, pass its `job_id` as `after_job_id` to queue the next question. Poll each question's own returned `job_id`. Separate chats can run concurrently.

Keep polling the same job while `running`, respecting `poll_after_seconds` and `execution_deadline`. Do not duplicate a start to obtain its result. A failed predecessor causes its queued follow-up to fail without executing. For expired jobs, recover the task's outcome before retrying a read-only follow-up; never automatically retry a save or paid approval. See the [complete tool guidance](../README.md#available-tools).

### References and media

For a user-selected local file, request `reference_upload` only when the host can read the original bytes and perform an HTTPS PUT. Poll for `result.reference_upload`, upload with the exact returned headers, then submit the `upload_id` in `reference_upload_ids` in the same organization and conversation. Do not send Segwise credentials or cookies to storage, follow redirects, or display the signed upload URL. Images support PNG, JPEG, and WebP up to 50 MiB; video projects also accept MP4, MOV, and WebM up to 200 MiB. The plan request can attach up to ten selected IDs.

A host without file transfer can browse and select existing uploads. References remain personal chat uploads; saving an image to a brand group is a separate reviewed action.

Show returned preview images where supported. Pair each video poster with its playback link (`asset_url` for an own creative or `video_url` for a competitor), and retain a competitor's `source_url` as a separate ad-library link. If a poster is absent, keep the playback link. Retrieve an expired media link through a follow-up in the same conversation.

## Authentication and data

The package configures only `https://mcp.segwise.ai/mcp`. OAuth resource discovery is at `https://mcp.segwise.ai/.well-known/oauth-protected-resource/mcp`, with authorization-server metadata at `https://auth.segwise.ai/.well-known/oauth-authorization-server/oauth/2.1`. Grok uses the advertised authorization, registration, and token endpoints and manages the resulting credentials.

Optional user-selected reference uploads go to the short-lived HTTPS storage URL returned by Segwise. Media results link to Segwise media hosts or original ad-library entries. The hosted service can fetch individual user-shared Drive or Dropbox files to prepare brand previews. The package itself bundles no local-file reader, uploader, or shell command.

Questions, reference files the user chooses to transfer, and results pass between the client and the service or its storage. Segwise organization permissions limit data access. The [Segwise Privacy Policy](https://segwise.ai/privacy-policy), [Terms of Service](https://segwise.ai/tos), and the client's data policies apply. See [OAuth setup](oauth.md) for details.

## Verification

On December 3, 2026, the [public server card](https://mcp.segwise.ai/mcp/server-card) reported hosted service version `1.0.0`. The December 1 OAuth checks found the `segwise:analytics:query` scope, authorization code with PKCE (`S256`), and a `401` response with a resource-metadata challenge for an unauthenticated MCP request.

The marketplace component extractor recognizes plugin version `1.0.0` and exactly one `segwise` HTTP MCP server. These checks do not verify Grok Build sign-in or execution. The Grok CLI is not available in the preparation environment, and authenticated Grok Build installation, analytics, writes, uploads, and paid generation have not been run.

For an end-to-end test with an authorized test organization:

1. Run `grok plugin details segwise` and `grok mcp doctor`, then complete OAuth and list accessible organizations.
2. Ask two questions about the same organization in one Grok chat. Verify they share a conversation ID and have distinct job IDs. If the first job is running, verify the second queues behind it. Ask about the same organization in a new chat and verify it gets a fresh conversation ID.
3. Request a brand or custom-tag proposal and inspect the full preview/questions. Leave it pending unless the tester explicitly approves the relevant action.
4. Request a static or video plan and inspect its complete token estimates. Verify no generation starts without the tester's actual confirmation. Exercise paid renders, edits, or exports only with an agreed test-token budget.
5. Check reference selection and returned media presentation where supported by the host. For any approved write, inspect the saved result before considering a retry.

These steps are a test procedure, not recorded results.

## References

- [Grok Build plugin guide](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/09-plugins.md)
- [Grok Build MCP documentation](https://docs.grok.com/build/features/mcp-servers)
- [xAI marketplace contribution guide](https://github.com/xai-org/plugin-marketplace/blob/main/CONTRIBUTING.md)
- [Segwise support](https://help.segwise.ai)

The repository's [MIT license](../LICENSE) covers this plugin package. Hosted service access is governed by your Segwise agreement.
