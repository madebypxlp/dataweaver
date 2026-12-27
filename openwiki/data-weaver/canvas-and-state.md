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

## From store to canvas

1. A stream event writes results to the node, then registers cards. This order matters, because the sync code reads the node as soon as a card appears.
2. `useStoreShapeSync` watches `cards`. It derives content for new cards and calls `add`. It also handles a changed type, a changed chart style and removed cards.
3. If no content can be derived, no shape is made. The registry entry stays.

Shape IDs are built from their parts: `shape:<node>__<place>__table`, `__notes`, `__chart`, or `__chart__<variable>`. Comparison cards use `__comparison` as the place. Several modules build or match these IDs, so change them together.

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

Each returns a cleanup. Add new ones the same way in `atlas_provider.tsx`, and call the cleanup on unmount.

## Placement

Cards flow like text. The next card goes to the right of the last one until the row is full, then wraps below the tallest card. A row holds one, two or three cards, depending on window width. Moving a card makes it the new starting point. There is no collision check. `scopes/atlas/PLACEMENT.md` explains the model and its trade-offs.

## Export and import

Nothing is saved between visits. The intro panel tells users to export before they close the tab.

"Export canvas" downloads JSON with a version number, `nodes`, `latestNodeId` and `cards`. Import checks the version and the basic shape, then replaces those parts of the store.

The file does not contain:

- card positions or sizes; imported cards are placed again from scratch
- text or other shapes drawn directly on the canvas
- pasted or duplicated cards, which are not in the registry

If you change the shape of `nodes` or `cards`, raise `STATE_VERSION` in `store/serialization.ts`. Import refuses any other version, and there is no migration code.

The other six export formats in the menu are placeholders. Choosing one shows an "Unsupported export format" message.

## Cards the store does not know

A copied card, or a card brought back by undo after a delete, exists on the canvas but has no registry entry. Two features depend on that entry:

- Variable links in the card do nothing, because `cardRegisterChart` returns when the parent is unknown.
- Compare ignores the card, because selected results are looked up in the registry.

See [Cards and charts](cards-and-charts.md) for what a card renders and [Query pipeline](query-pipeline.md) for where results come from.
