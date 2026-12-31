---
type: Component guide
title: Data Weaver cards and charts
description: The card types on the canvas, how each is built, how charts pick their style and data source, and the steps to add a chart style or card type.
tags: [data-weaver, cards, charts, components, recharts]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-9723f83bada221c22b0e6aec
    resource: repo://dataweaver/apps/web/src/components/elements/card/chart/chart.tsx
  - id: openwiki-source-448807d834555dd6668d8865
    resource: repo://dataweaver/apps/web/src/components/elements/card/text.tsx
  - id: openwiki-source-000bdd1d075719701bd1b0c1
    resource: repo://dataweaver/apps/web/src/components/elements/card/use_card_auto_height.ts
  - id: openwiki-source-af4e37fe469c49c0c0df7d75
    resource: repo://dataweaver/apps/web/src/components/primitives/html_parsed.tsx
  - id: openwiki-source-6fcf129941a9f08a65db8574
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/helpers.ts
  - id: openwiki-source-5ac9536e24caa98a2a56e267
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/query_provider.tsx
  - id: openwiki-source-c82ba7d628467f886571cfff
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/shapes/card.tsx
  - id: openwiki-source-0ae06d2e4f4a834362d0c3ea
    resource: repo://dataweaver/apps/web/src/components/scopes/atlas/sync_store.ts
  - id: openwiki-source-679528b2d1f28afe1bc81c53
    resource: repo://dataweaver/apps/web/src/server/steps/parse_query.ts
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Data Weaver cards and charts

Every result on the canvas is a card. Users cannot build cards by hand. The query flow creates them, or a user opens one from a variable link.

All paths on this page are under `dataweaver/apps/web/src/`.

## Card types

| Registry type | Content | Drawn by |
| --- | --- | --- |
| `table` | Variables, sources and reasons for one place | `Card.Text` |
| `notes` | Coverage, introduction and insights, or a comparison | `Card.Text` |
| `chart` | One variable, or several series in a comparison | `Card.Chart` |
| `loading` | Placeholder. Supported by the sync code, but no code registers one | `Card.Text` |

The tldraw shape knows only two variants, `text` and `chart`. A `table` card is stored on the canvas as `text`.

A question about one place gives a table, a notes card and a chart of the first variable, if that variable has data. A question about several places gives one table per place, one comparison note, and one chart per variable in the comparison.

If a question names several places but only one returns data, the canvas shows that place's table and nothing else. The per-place notes and chart are left out because the question had several places, and the comparison needs at least two results.

## How a card is built

1. `scopes/atlas/sync_store.ts` turns a query result into card content.
2. `scopes/atlas/helpers.ts` turns the content into a tldraw shape.
3. `scopes/atlas/shapes/card.tsx` declares the shape, validates its props and renders the right component.
4. `elements/card/base.tsx` supplies the frame, action bar, drag handle and text selection rules.

Shape props have two definitions: the TypeScript interface and the tldraw validators in `ShapeCardUtil.props`. Update both when you add a field.

## Text cards

The body is HTML from the server. `HtmlParsed` cleans it with DOMPurify and an allowed list of tags. To show a new tag, add it to `ALLOWED_BODY_TAGS` in `elements/card/text.tsx` and style it in the module beside it.

Links that start with `#fetch` become buttons. A click opens a chart for that variable and place, or moves to the chart if it is already open. Other links work only if they start with `http` or `https`.

## Chart cards

- **Style.** The saved style wins. Without one, a chart with more than 15 points in total is a line chart, and the rest are vertical bars.
- **Source.** Each variable can have several facets, meaning data sources. The user can switch between them. In a comparison, each series has its own selector.
- **Table tab.** Every chart has a table view of the same data.
- **Series.** `merge_series_data.ts` joins series by date and fills gaps with null. Colours repeat after six series.
- **Same place, many variables.** The comparison chart draws every variable for that place on one chart.

The chosen style is written to both the store and the shape. The chosen source is local to the component, so an export does not keep it.

## Card height

`useCardAutoHeight` sets the height from the rendered content. It stops once a user resizes a text card. Chart cards always return to their content height. Default sizes are in `CARD_VARIANT_SIZE_DEFAULT` in `scopes/atlas/config.ts`.

## Add a chart style

1. Add the name to `ChartStyle` in `server/types.ts`.
2. Add it to the `chartStyle` validator in `scopes/atlas/shapes/card.tsx`.
3. Write the component next to `data_chart_line.tsx`. Add its branch in `chart.tsx` before the last `else`, which draws a line chart for any style it does not know.
4. Add it to `CHART_STYLE_OPTIONS` in `menu_chart_options.tsx`.
5. Add it to `VALID_CHART_STYLES` in `server/steps/parse_query.ts`, and to the supported list in `server/config/skills/parse_query.md`. Rule 3 under the chart style rules tells the model to refuse any style except the three it names, so change that rule and its options too. Without this step, typed requests for the style do not work.
6. Run `pnpm lint` and `pnpm build`. Then pick the style from the menu, ask for it in words, and export and import the canvas.

## Add a card type

1. Add the type to `CardType` in `server/types.ts`.
2. Add a content interface to `AtlasContent` in `helpers.ts`, and handle it in `contentToShape`.
3. Give it a default size in `config.ts`.
4. Derive its content in the `deriveContentForCard` switch in `sync_store.ts`. If this returns null, no card appears and nothing is logged.
5. Add the variant to the validators and to `#renderCard` in `shapes/card.tsx`.
6. Add the component to `elements/card/index.ts`.
7. Register the card in the stream handler in `query_provider.tsx`, after the data it needs is on the node.
8. Run `pnpm lint` and `pnpm build`, then follow the manual check in [Checks and traps](../operations/checks-and-traps.md).

See [Canvas and state](canvas-and-state.md) for the registry and [UI conventions and tokens](ui-conventions-and-tokens.md) for styling rules.
