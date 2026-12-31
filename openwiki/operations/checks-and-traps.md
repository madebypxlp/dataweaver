---
type: Testing guide
title: Checks and traps
description: Which checks exist for each part, what they do not cover, and the changes and failures that are easy to miss.
tags: [testing, linting, debugging, risks]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-8ff7a2e0cba347e49cf9e023
    resource: repo://cloudbuild.test.yaml
  - id: openwiki-source-fe7e6756c5c0c3ccf65debec
    resource: repo://dataweaver/apps/web/package.json
  - id: openwiki-source-7c5a9a0a389484d8a9315355
    resource: repo://dataweaver/apps/web/src/app/api/query/route.ts
  - id: openwiki-source-aaf430aac557e0566515f6e6
    resource: repo://dataweaver/apps/web/src/server/steps/data_discovery.ts
  - id: openwiki-source-f6a7033179448ff5a86ed227
    resource: repo://dataweaver/package.json
  - id: openwiki-source-97a36f9ea46cc16f916b934b
    resource: repo://FRONTEND_CONVENTIONS.md
  - id: openwiki-source-5aeffdcbeae2d91677317521
    resource: repo://gcf/base.go
  - id: openwiki-source-5b66f1d788914d416ccb0dca
    resource: repo://gcf/base/local/deploy.sh
  - id: openwiki-source-1c46c0842c327b1016b387a0
    resource: repo://gcf/base/local/local.yaml
  - id: openwiki-source-581d99169a482aa7ce6e1b19
    resource: repo://gcf/custom.go
  - id: openwiki-source-aa555ed2fd2547ba84605859
    resource: repo://gcf/lib/common.go
  - id: openwiki-source-a091a67422a184aebd573fc5
    resource: repo://gcf/proto/dc_manifest.proto
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Checks and traps

## What checks exist

| Part | Command | Covers |
| --- | --- | --- |
| Data Weaver | `pnpm lint`, `pnpm build` | Types, Biome, Stylelint, compile |
| Narratives | `npm run lint`, `npm test` | Types, hash routing, observation helpers |
| Cloud Functions | `go test ./...` in `gcf/` | Folder layout, manifest, topic name |
| Dataflow job | `test.sh` in `bigtable_automation/java/dataflow/` | Manual run. It deletes and remakes the test table you name |

Only the Go tests have a CI file, `cloudbuild.test.yaml`. No CI file runs lint or tests for either front end. Run them yourself.

Data Weaver has no automated tests, though `FRONTEND_CONVENTIONS.md` requires them for new code. The local `AGENTS.md` asks for lint, a build and a manual check.

## Not covered by any test

- the query route, prompts and stream events
- the store, canvas sync, placement, import and export
- the Narratives chat reducer, saved sessions and branding
- the trigger handling in `gcf/base.go` and `gcf/custom.go`
- the Java job

## Manual check for Data Weaver

1. Ask about one place. Expect a table, notes and a chart.
2. Ask about two places. Expect two tables, one comparison note and comparison charts.
3. Click a variable link. A chart opens and the camera moves to it.
4. Select a chart and type "make this horizontal".
5. Select two charts and ask to compare them.
6. Cancel a question while it runs.
7. Export the canvas, reload, and import the file.

## Failures that look like something else

**Data Weaver**

- "No data" in a table can mean the observation API failed. Errors there are caught and not logged.
- A skipped place can mean a tool timeout, a reached tool limit, a bad model reply, no variables or no place ID. The message is the same for the first two.
- An `error` that clears all of a question's cards can come from one failed Gemini call on the last place.
- A question that ends normally with cards missing can be a dropped connection. The browser treats a closed stream as complete.
- Several places asked and only one table shown means the other places had no data. That case makes no notes and no chart.
- A link that does nothing on a copied or restored card is a missing registry entry. On a normal card, its variable or place has no result. See [Canvas and state](../data-weaver/canvas-and-state.md).

- An import that leaves cards where they were met the same card IDs on the canvas. Reload first. See [Canvas and state](../data-weaver/canvas-and-state.md#export-and-import).

**Cloud Functions**

- `DoesObjectExist` returns true for any error except "not found". A permission problem on the control folder therefore looks as if the import already ran.
- When `launched.txt` exists, the code wraps an empty error, which gives no error at all. The function ends as a success, with no message about the skip. To load a table again, remove `launched.txt` and the old table first.
- `gcf/base/local/deploy.sh` without `flex` reads a config that points at a Flex Template but does not export `tempLocation`, so the launch fails. Use `flex`.
- A custom import that misses data can have several MCF table folders in one import. Only the last is kept. See [Import automation](../bigtable-import/import-automation.md).

**Narratives**

- Default colours and logo mean the branding request failed, or the agent returned no branding and no address. Only a failure logs a `[branding]` warning in the console.
- Empty charts can mean the external component script did not load.
- An answer in the wrong chat, or one that stops growing, comes from switching sessions during a stream.
- An old chat with its last turn missing had a stream that never sent `done`.

## Changes that need care

| Change | Also change |
| --- | --- |
| JSON fields in a prompt | The matching interface and renderer |
| A stream event | `server/types.ts`, the route and `query_provider.tsx` |
| Shape ID format or `__comparison` | `query_provider.tsx`, `store.ts` and `sync_store.ts` |
| Store shape | `STATE_VERSION` |
| Card props | The interface and the tldraw validators |
| Colour tokens | Run `pnpm generate:tokens` |
| Dataflow parameters | Java options, template metadata and both launch functions in the Go launcher |
| Function settings | Config files, local scripts and `main.tf` in Terraform |
| Dataflow template version | Every place listed in [Builds and deploys](builds-and-deploys.md#dataflow-template) |
| Data Weaver deploy flags or secrets | `cloudbuild.dataweaver.yaml` and `deploy.sh` |
| `gcf/proto/dc_manifest.proto` | It is a copy from another repository. Its header says not to edit it here |

See [Query pipeline](../data-weaver/query-pipeline.md), [Cards and charts](../data-weaver/cards-and-charts.md), [Narratives app](../narratives/narratives-app.md) and [Import automation](../bigtable-import/import-automation.md).
