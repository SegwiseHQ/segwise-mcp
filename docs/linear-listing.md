# Segwise — Linear listing update

Updated December 1, 2026. Requested replacement copy for [the existing listing](https://linear.app/integrations/segwise).

## Short description

Analyze creative performance and generate static and video ads with Linear Agent

## Overview

Bring Segwise creative intelligence and ad generation into Linear Agent. Analyze performance and tracked competitor ads, turn findings into creative briefs and Linear issue drafts, and generate static or video ads from plans you review.

## How it works

Connect through OAuth to compare ad performance by app, network, campaign, creative, or AI tag. Preview your ads, explore competitor ads already tracked in Segwise, and use saved creative suggestions to plan what to test. You can read, create, or update Segwise dashboard reports, define custom AI tags, and review changes to brand guidelines and reference images.

Use images or footage already uploaded to Segwise to plan new ads. For static ads, review the concepts, copy, sizes, references, and token estimate before approving generation. In video-enabled organizations, brainstorm concepts, revise a written storyboard, choose a 480p draft or 1080p video, and request timestamped edits to a video made in the conversation. Open the finished images and videos from the returned links.

Report and tag operations persist changes in Segwise; brand changes require review and an explicit Save reply. Generation, video edits, and full-quality exports can spend organization tokens after you approve the displayed plan and applicable charges. These approvals must come from you. Segwise cannot launch campaigns or change ad-network budgets. Requests create temporary jobs and may save conversation history.

## Configure

A Linear workspace administrator enables MCP connectors and adds https://mcp.segwise.ai/mcp to the workspace connector directory using Automatic authentication. Each user opens Settings → Personal → Agent personalization, adds Segwise, and signs in with their own Segwise account. Choose an organization you can access. Analytics requires connected data; video creation requires video access for that organization. Use existing Segwise uploads as references. Review the returned proposals and cost estimates before approving saves or generation. Full setup: https://github.com/SegwiseHQ/segwise-mcp/blob/main/docs/linear.md

## Links and assets

- Category: AI clients / MCP
- Website: https://segwise.ai
- Setup guide: https://github.com/SegwiseHQ/segwise-mcp/blob/main/docs/linear.md
- MCP documentation: https://github.com/SegwiseHQ/segwise-mcp
- Contact: shobhit@segwise.ai
- [Download icons and updated showcase](assets/linear/README.md)
- Showcase caption: Analyze creative performance, review a priced plan, and generate static or video ads with Segwise in Linear Agent.

## Reviewer notes

The earlier listing describes an analytics-only workflow and says Segwise does not modify creative assets. Replace that description with the copy above: the production server now supports saved report writes, custom tag creation, reviewed brand edits, static generation, and video generation/editing for eligible organizations. Generation can spend organization tokens after explicit approval. Campaign launches and ad-network budget changes remain outside the MCP's capabilities.

Remote Streamable HTTP MCP server with OAuth 2.1 authorization code + PKCE (S256). Dynamic OAuth client registration is supported, subject to Segwise's allowed-callback policy. The callback https://linear.app/connect/mcp/callback was registered for the original successful Linear connection test. Use Automatic authentication; no shared client secret or manually entered API key is required. Protected resource metadata: https://mcp.segwise.ai/.well-known/oauth-protected-resource/mcp . Authorization metadata: https://auth.segwise.ai/.well-known/oauth-authorization-server/oauth/2.1 . The existing segwise:analytics:query grant covers analytics and the supported report, tag, brand, and generation workflows; it is not an analytics-only permission. User access, feature availability, explicit save/generation confirmation, and token balances apply. The production server card currently reports version 0.5.0. Setup guide: https://github.com/SegwiseHQ/segwise-mcp/blob/main/docs/linear.md

The production server card reports version 0.5.0, and the production tool descriptions advertise these capabilities. The original Linear connection test verified OAuth, the three tools, organization access, and query completion. No paid generation or report, tag, or brand mutations were run for this documentation update.
