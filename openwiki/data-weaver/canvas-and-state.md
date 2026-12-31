---
type: Architecture
title: Data Weaver canvas and state
description: How the Zustand store and the tldraw canvas stay in step, how cards are placed, and what export, import, copy and undo do and do not keep.
tags: [data-weaver, tldraw, zustand, state, import-export]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-db37e1f83bf27ea879e50d3c
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/atlas_provider.tsx
  - id: openwiki-source-8ee07a5066f1e103e78ba94c
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/components/in_front_of_canvas/export/status_selected.tsx
  - id: openwiki-source-7ff355a2623f1f18b94df803
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/PLACEMENT.md
  - id: openwiki-source-5a08c8b37ae14c722b169df2
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/register_card_placement.ts
  - id: openwiki-source-e3c97d7d71767fe7505c4344
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/register_card_store_sync.ts
  - id: openwiki-source-0ae06d2e4f4a834362d0c3ea
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/sync_store.ts
  - id: openwiki-source-091faa08d7b33c2d2b9c8db3
    resource: repo://dataweaver/apps/web/src/server/types.ts
  - id: openwiki-source-56fbadfaa7a6f27fb959a1c0
    resource: repo://dataweaver/apps/web/src/store/serialization.ts
  - id: openwiki-source-c49b8eba8a462fb69d4e82c4
    resource: repo://dataweaver/apps/web/src/store/store.ts
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Data Weaver canvas and state

There are two sources of state. The Zustand store holds questions, results and the card registry. The tldraw editor holds shapes: position, size and rendered content. Code in `components/scopes/atlas/` keeps them in step.

All paths on this page are under `dataweaver/apps/web/src/`.

## Provider order

`app/(atlas)/layout.tsx` mounts `AtlasProvider`. Inside it come `QueryProvider`, `ExportProvider`, the tldraw canvas and the page. The page in `scopes/page_home` draws the prompt form, the status box and follow-up questions.

`AtlasProvider` exposes the editor and an `add` function. Calls to `add` before tldraw mounts are held in a promise and run once the editor is ready.

## The store

`store/store.ts` holds:

- `nodes`: one history node per question, with its parent, parsed query, results by place, comparison and status.
- `cards`: a registry entry per card, with its shape ID, node, type, place and variable.
- `latestNodeId`, `isProcessing`, `currentStatus` and `focusTarget`.

The parent of a new question is the newest node among the selected cards. With nothing selected it is the latest node.

Cancelling a question removes its node and cards. A failed question keeps its node, marked `error`, and loses its cards.

Closing a follow-up panel also removes the whole node, with any cards it produced. `nodeDismissFollowUp` uses the same `removeNode` as cancel, although its name suggests that it only hides the panel.

## From store to canvas

1. A stream event writes results to the node, then registers cards. This order matters, because the sync code reads the node as soon as a card appears.
2. `useStoreShapeSync` watches `cards`. It derives content for new cards and calls `add`. It also handles a changed type, a changed chart style and removed cards.
3. If no content can be derived, no shape is made. The registry entry stays.

Shape IDs are built from their parts: `shape:<node>__<place>__table`, `__notes`, `__chart`, or `__chart__<variable>`. Comparison cards are `shape:<node>__comparison__notes` and `shape:<node>__comparison__chart__<variable>`. Their registry entry has `placeDcid: '__comparison'`, with two leading underscores. `query_provider.tsx` and `store.ts` build the IDs, and `store.ts` and `sync_store.ts` match `__comparison`, so change them together.

When a shape is deleted on the canvas, `register_card_store_sync.ts` removes its registry entry. Nothing does the reverse for a shape that appears on the canvas.

## Systems registered on mount

| Module | Job |
| --- | --- |
| `register_card_placement.ts` | Where cards land, and moving the camera to them |
| `register_card_clones.ts` | Copies of a card that is still loading follow the original |
| `register_card_store_sync.ts` | Unregister deleted cards |
| `register_card_tab_navigation.ts` | Tab moves through card content in reading order |
| `register_card_bring_to_front.ts` | A moved card goes to the top |
| `register_card_focus.ts` | Pan to a chart opened from a link |

`registerCardPlacement` and `registerCardClones` return an object with a `cleanup()` method. The other four return the cleanup function itself. To add one, register it in `mounted` in `atlas_provider.tsx` and call its cleanup in the function that `mounted` returns.

## Placement

Cards flow like text. The next card goes to the right of the last one until the row is full, then wraps below the tallest card. A row holds one, two or three cards, depending on window width. Moving a card makes it the new starting point. There is no collision check. `scopes/atlas/PLACEMENT.md` explains the model and its trade-offs.

## Export and import

Nothing is saved between visits. The intro panel tells users to export before they close the tab.

"Export canvas" downloads JSON with a version number, `nodes`, `latestNodeId` and `cards`. Import checks the version and the basic shape, then replaces those parts of the store.

The file does not contain:

- card positions or sizes; cards that are not already on the canvas are placed again from scratch
- text or other shapes drawn directly on the canvas
- pasted or duplicated cards, which are not in the registry
- the data source chosen on a chart

Copied cards, drawings and other shapes that the store does not know stay on the canvas after an import.

Two import cases to know:

- A card whose ID is already on the canvas is not placed or filled again. Only a changed type or chart style is applied. Reload the page before the import to get a clean canvas.
- Import does not stop a running question. Later events can then register cards for a question that is no longer in the store, and these never appear. Cancel the question first.

If you change the shape of `nodes` or `cards`, raise `STATE_VERSION` in `store/serialization.ts`. Import refuses any other version, and there is no migration code, so files saved before then stop working. Import checks only that the main parts exist, not each field. A breaking change without a new version is accepted and fails later.

### Add saved state

1. Add the field to `HistoryNode` or `CardEntry` in `server/types.ts`. Both are saved whole.
2. Set it through an action in `store/store.ts`.
3. For a new top-level part of the store, add it to `StateEnvelope`, `exportState`, `importState` and `hasValidState` in `store/serialization.ts`.
4. Make the field optional if old files should still load. If not, raise `STATE_VERSION`.
5. Check by exporting, reloading and importing.

The other six export formats in the menu are placeholders. Choosing one shows an "Unsupported export format" message.

## Cards the store does not know

A copied card, or a card brought back by undo after a delete, exists on the canvas but has no registry entry. Three features depend on that entry:

- Variable links in the card do nothing, because `cardRegisterChart` returns when the parent is unknown.
- The card gives no context to the next question.
- Compare ignores the card, because selected results are looked up in the registry.

A link on a normal card can also do nothing. If its variable or place is not in that question's results, an entry is registered but no chart can be made.

See [Cards and charts](cards-and-charts.md) for what a card renders and [Query pipeline](query-pipeline.md) for where results come from.
