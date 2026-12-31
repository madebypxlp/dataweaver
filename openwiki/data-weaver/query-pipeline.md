---
type: Workflow
title: Data Weaver query pipeline
description: How a typed question becomes streamed results, covering the API route, Gemini and Data Commons calls, prompts, configuration and failure behaviour.
tags: [data-weaver, api, sse, gemini, mcp, prompts]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-923eef7eb75eb8ff1fcb79a1
    resource: repo://dataweaver/apps/web/src/app/api/combine/route.ts
  - id: openwiki-source-7c5a9a0a389484d8a9315355
    resource: repo://dataweaver/apps/web/src/app/api/query/route.ts
  - id: openwiki-source-5ac9536e24caa98a2a56e267
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/query_provider.tsx
  - id: openwiki-source-7571da728d1dbf3f9b60baa8
    resource: repo://dataweaver/apps/web/src/server/clients/mcp.ts
  - id: openwiki-source-991768fc10e87f6d89820fc4
    resource: repo://dataweaver/apps/web/src/server/config/index.ts
  - id: openwiki-source-aaf430aac557e0566515f6e6
    resource: repo://dataweaver/apps/web/src/server/steps/data_discovery.ts
  - id: openwiki-source-2cca921493383c0d59e65a58
    resource: repo://dataweaver/apps/web/src/server/steps/observations.ts
  - id: openwiki-source-679528b2d1f28afe1bc81c53
    resource: repo://dataweaver/apps/web/src/server/steps/parse_query.ts
  - id: openwiki-source-d4e352621a3ba80672509406
    resource: repo://dataweaver/apps/web/src/server/steps/render_result_html.ts
  - id: openwiki-source-091faa08d7b33c2d2b9c8db3
    resource: repo://dataweaver/apps/web/src/server/types.ts
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Data Weaver query pipeline

A question goes to one endpoint, `POST /api/query`. The route runs every step on the server and streams events back. The browser turns those events into cards.

All paths on this page are under `dataweaver/apps/web/src/`.

## The flow

```mermaid
flowchart TD
  A[Prompt form] --> B[runPrompt in query_provider]
  B --> C[POST /api/query]
  C --> D[Safety check]
  D --> E[Parse query]
  E --> F{Early exit?}
  F -->|follow-up, chart style, compare| J[Stream events]
  F -->|no| G[Tool loop per place]
  G --> H[Fetch time series]
  H --> I[Compare places if two or more]
  I --> J
  J --> K[Store and canvas]
```

1. **Collect context.** `runPrompt` reads the selected cards, finds the parent question, and builds a chain of up to ten earlier questions. It creates a history node, then starts the stream.
2. **Safety.** `server/steps/safety.ts` checks the prompt before anything else. A blocked prompt returns a follow-up with four example questions.
3. **Parse.** `server/steps/parse_query.ts` asks Gemini for places, topic, titles, date range and intent. If the reply is not JSON, the whole query is used as both place and topic.
4. **Resolve places.** A follow-up with no place uses the places of the selected cards. If there is still no place, the route uses `Earth`.
5. **Early exits.** The route stops here if the parser asked a follow-up question, asked to change a chart style, or asked to compare selected charts.
6. **Discover.** The route lists the tools on the Data Commons MCP endpoint and offers them to Gemini. `runToolLoop` runs once per place, one place at a time.
7. **Load data.** The place ID is the `placeDcid` in the model's JSON reply. Only if that is empty does the route use the first place listed in a `search_indicators` reply. For each variable the model chose, the server calls `/v2/observation` on the Data Commons API. Variables for one place load in parallel.
8. **Render.** `render_result_html.ts` builds Markdown and converts it to HTML for the table and notes cards.
9. **Compare.** If two or more places returned results, Gemini writes one comparison. Per-place notes are left out in a multi-place query.
10. **Follow up.** The route sends at most one follow-up. If there are no results and no follow-up, it sends a generic one. When the question named no place it empties `options`, but the browser then shows four random example prompts instead (`components/scopes/page_home/follow_up.tsx`).

## Stream events

Each event is a server-sent event whose `data` is JSON with a `type`. The names and shapes live in `server/types.ts`, which the browser also imports.

| Event | Meaning |
| --- | --- |
| `status` | Progress text |
| `parsed_query` | Structured form of the question |
| `tool_call` | A tool the model used. The browser handler has no case for it |
| `query_result` | Data for one place |
| `comparison_result` | Cross-place narrative and chart list |
| `follow_up` | A question back to the user |
| `chart_style_change` | Restyle the selected charts |
| `place_skipped` | One place failed, with a reason |
| `complete`, `error` | End of the stream |

If the stream closes without `complete` or `error`, `use_streaming_query.ts` makes up a `complete` event. A dropped connection therefore looks like a finished question with cards missing.

## The second endpoint

`POST /api/combine` compares results sent in the request body and needs at least two. No browser code in this repository calls it. The compare feature in the interface goes through `/api/query`, which accepts one selected result or more.

## Prompts

Prompts are Markdown files in `server/config/skills/`: `safety`, `parse_query`, `data_discovery` and `data_comparison`. The body is the system prompt. The loader reads only two frontmatter fields:

- `maxToolCalls` limits the tool loop. `data_discovery` sets 10.
- `regexPatterns` feeds the pattern part of the safety check.

The prompts define the JSON the server expects. Links in the form `#fetch=...&place=...` are also part of this contract: the text card turns them into buttons that open charts.

Prompt files and service settings are cached in memory after the first read. Restart the server to be sure an edit is live.

## Configuration

`server/config/default_services.json` holds the default endpoints, models and API version. `server/config/index.ts` lets environment variables override each one. The full list is in [Builds and deploys](../operations/builds-and-deploys.md#environment-variables).

## Recipes

**Change a prompt or its JSON.** Edit the file in `server/config/skills/`. If a field name changes, change the interface in `server/types.ts` or in the step that parses it, then `render_result_html.ts` if it is shown. The model's reply is parsed at run time, so `pnpm lint` cannot catch a mismatch. Restart, then ask a one-place and a two-place question.

**Add a stream event.**

1. Add the name to `STREAM_EVENT` and the shape to the `StreamEvent` union in `server/types.ts`.
2. Emit it in `app/api/query/route.ts`, before `complete`.
3. Add a case in `handleStreamEvent` in `components/scopes/atlas/query_provider.tsx`. Without one the event is ignored with no error.

**Add a setting.** Add the default to `default_services.json`, then the field and its override in `server/config/index.ts`. If the live service needs a value, add it to both `cloudbuild.dataweaver.yaml` and `deploy.sh`. They are separate copies.

**Add a step.** Put it in `server/steps/`, call it from the route, and pass `signal` on so that Cancel stops it. Decide whether a failure should skip the place, be logged, or end the question.

## Failure behaviour

- **Gemini fails during parsing or discovery, or the MCP tool list cannot be read.** The whole question ends in an `error` event, even if earlier places already returned data. The browser then removes all of that question's cards.
- **A tool call fails or times out.** MCP calls stop after 30 seconds. The loop returns no text and the place is skipped.
- **The tool limit is reached.** The loop ends without an answer and the place is skipped. The limit is checked between rounds, so a round with several calls can pass it.
- **The observation API fails.** `fetchTimeSeries` catches every error and returns no data. The table then says "No data", as it would for a real gap.
- **The model's reply is not usable.** Text that is not JSON, no variables, or no place ID each skip that place. If the reply has no variables but asks a question back, that question becomes the follow-up.
- **The comparison fails.** In a multi-place query it is logged and dropped. In a compare request it becomes an `error` event.
- **The user cancels.** The abort signal reaches the tool loop, MCP and observation calls. It is not passed to the safety, parse or comparison calls.

See [Canvas and state](canvas-and-state.md) for what the browser does with the events, and [Checks and traps](../operations/checks-and-traps.md) for test coverage.
