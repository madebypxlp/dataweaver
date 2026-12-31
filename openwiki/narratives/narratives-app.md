---
type: Architecture
title: Narratives app
description: The Vite and React front end for Custom Data Commons instances, covering routing, streamed chat, saved sessions, branding, the metrics dashboard and embedded tools.
tags: [narratives, chat, sse, branding, dashboard]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-b951eeb3a19260d2ef4eac8c
    resource: repo://narratives/src/app.tsx
  - id: openwiki-source-56ee2ec014e44f15cf7330c7
    resource: repo://narratives/src/components/header.tsx
  - id: openwiki-source-efdcbcdab44e1fe54b233c6b
    resource: repo://narratives/src/components/iframe_upstream_tool.tsx
  - id: openwiki-source-67cbc9ac1d1d03118ade207b
    resource: repo://narratives/src/components/metrics_page.tsx
  - id: openwiki-source-e29aa2ab2ef122a92df63a4d
    resource: repo://narratives/src/components/tile_chart.tsx
  - id: openwiki-source-7181f9cdf0921b556053a1e1
    resource: repo://narratives/src/config/nav_config.ts
  - id: openwiki-source-b03ce38748a52ec338f1c6c2
    resource: repo://narratives/src/hooks/chat_session_context.tsx
  - id: openwiki-source-18a76afaa3ef92f1a8b5d662
    resource: repo://narratives/src/hooks/use_branding.ts
  - id: openwiki-source-bf83f6f7619fc480fc558426
    resource: repo://narratives/src/hooks/use_hash_route.ts
  - id: openwiki-source-1f8c5d04c51c0472daea8165
    resource: repo://narratives/src/hooks/use_sse_chat.ts
  - id: openwiki-source-5e772fff108f5cf830669168
    resource: repo://narratives/src/utils/datacommons_component.tsx
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Narratives app

`narratives/` is a single-page app for a Custom Data Commons instance. It has no server code. It expects a Data Commons backend and an agent service on the same origin. Neither is in this repository.

All paths on this page are under `narratives/`.

## Views

`src/app.tsx` picks a view from the URL hash. An unknown route shows the Data Agent.

| Hash | View | Data from |
| --- | --- | --- |
| `#/agent` or empty | Chat | `/agent/chat/stream` |
| `#/metrics` | Metrics dashboard | Data Commons web components, through the page origin |
| `#/download` | Download tool | iframe of `/tools/download` |
| `#/statvar` | Variable explorer | iframe of `/tools/statvar` |

Changing tabs starts a new chat if the current one has messages and is not streaming. The old chat stays in the drawer.

## Chat flow

1. `data_agent.tsx` sends the trimmed message through `useSseChat`.
2. The hook posts the message, earlier turns and the server session ID to the agent.
3. It reads `data:` lines as JSON and applies every known field in an event. One event can carry several fields, such as a chart and the end marker. The exception is sources: if an event has more than one of `mcp_sources`, `kb_sources` and `provenance`, only the first in that order is used.
4. The answer panel shows Markdown, sources, up to three charts and follow-up questions.

The wire format uses snake_case. `use_sse_chat.ts` maps it to camelCase in one place, and also accepts an older single-chart format. Change the mapper when the agent's format changes.

Pressing Stop keeps the partial answer and marks the turn as done.

Only a `done` or `error` field, a failed request or Stop ends a turn. If the stream closes without one of these, the turn keeps its last status. It then shows no export button or follow-up questions, and is dropped on the next page load.

## Saved sessions

`chat_session_context.tsx` keeps all chats in the browser's local storage under a versioned key. It can move one older single chat into the new format. Turns that were still streaming when the page closed are dropped on load. A failed write is ignored.

Streamed updates go to whichever session is current when they arrive, at the turn number the question had in its own chat. The drawer and the new-chat button work during an answer. If a user switches then:

- a chat with as many turns or more gets the text added to the wrong turn
- a shorter or empty chat drops the updates
- the agent's session ID is saved on the new chat
- the first chat keeps an unfinished turn, which is dropped on the next page load

To fix or extend this, tie the setters in `chat_session_context.tsx` to the session that sent the message, not to `currentId`.

## Branding

`use_branding.ts` runs once at start:

1. It asks `/agent/brand` for the branding file, or for the address of a bucket that holds it.
2. If only an address comes back, it fetches `branding.json` from there.
3. It merges the result over `DEFAULT_BRAND` and sets `--brand-*` CSS variables.

Any failure falls back to the defaults with a console warning. Each request has a 15 second limit.

The file can set the instance name, colours, fonts, logo, suggestions and metrics. It can also set `navigation` and `footer_text`, but no component reads them. Tabs come from `nav_config.ts`, and the footer text is fixed in the chat view.

## Metrics dashboard

`metrics_page.tsx` reads tabs and tiles from `metrics.tabs` in the branding file. Without it, a built-in set is shown. A tile's `type` becomes a `<datacommons-...>` element, `title` becomes the card heading, and the other fields become attributes. To change a dashboard for one instance, edit its branding file, not the code.

## Charts are web components

`index.html` loads the Data Commons component script from `datacommons.org`. Charts need that script and the instance's own `/api` routes.

Always use `DataCommonsComponent` to render one. It creates the element once and then changes only the attributes that differ. If `tag` changes, the old element stays, so give the component a new `key`. The comments in that file explain the React 19 crash this avoids.

An answer shows at most three charts. The first three are taken before incomplete ones are removed, so one bad entry leaves fewer than three. A chart needs a variable, and either places or a parent place with a child type. A chart type without a mapping in `tile_chart.tsx` is drawn as a line.

`src/api/dc_observations.ts` has typed fetch and pivot helpers with tests, but no component imports it.

## Embedded tools

`iframe_upstream_tool.tsx` loads backend pages in an iframe and injects CSS to hide their header and footer. This works only on the same origin. The CSS targets IDs in the backend's pages, so a backend change can bring the old header back.

## Recipes

**Add a view.** Add a case in `renderContent` in `src/app.tsx` and an entry in `src/config/nav_config.ts` with the same route name. A route missing from `app.tsx` shows the chat with no error.

**Add a stream field.** In `src/hooks/use_sse_chat.ts`, add it to `SseEvent`, to `ChatTurn`, and to `applyEvent`. Turns are saved in the browser, so make the new `ChatTurn` field optional or old chats will lack it. Show it in `src/components/panel_answer.tsx`.

**Add a branding field.** In `src/hooks/use_branding.ts`, add it to `RawBranding` and `Branding`, map it in `mapRawToBranding`, and add a default to `DEFAULT_BRAND` if it needs one. A field that is not mapped is dropped. For a colour or font, also set the variable in `applyCssVars` and use it in the `@theme` block of `src/index.css`.

**Check any change** with `npm run lint` and `npm test`. The tests cover only hash routing and the observation helpers, so try the chat against a real agent too.

## Local development

`vite.config.ts` proxies `/api`, `/agent`, `/tools` and several asset paths. `BACKEND_URL` and `AGENT_URL` set the targets and can go in `narratives/.env.local`. `DISABLE_HMR` is read from the shell only, not from that file. See [the variable table](../operations/builds-and-deploys.md#environment-variables). The proxy exists only in development. A new backend path needs its own proxy line, or the dev server answers it instead.

Commands: `npm run dev`, `npm run build`, `npm run lint` (type check only) and `npm test`. The README leaves out `npm test`. It also names `useHashRoute.ts`; the file is `use_hash_route.ts`.

See [Builds and deploys](../operations/builds-and-deploys.md) and [Checks and traps](../operations/checks-and-traps.md).
