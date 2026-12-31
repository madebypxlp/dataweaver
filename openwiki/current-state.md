---
type: Guide
title: Current state
description: What works, what is unfinished, what the docs get wrong, and where to look when something fails.
tags: [status, gaps, debugging]
---

# Current state

This page covers all four parts of the repository. "Working" means wired up in code, not checked on a server.

## How it works

The path of a Data Weaver question is drawn in [Query pipeline](data-weaver/query-pipeline.md#the-flow). This is how a cache reaches Bigtable:

```mermaid
flowchart TD
  Init["init.txt is written"] --> Seen{"launched.txt exists?"}
  Seen -->|"yes"| Stop["Stop, no error"]
  Seen -->|"no"| Table["Create the Bigtable table"]
  Table --> Launch["Launch the Dataflow job"]
  Launch -->|"error"| Drop["Delete the table"]
  Launch --> Mark["Write launched.txt"]
  Launch --> Load["The job loads the rows"]
  Load --> Done["The job writes completed.txt"]
  Done --> Log["The function writes a log line"]
```

*From `gcf/base.go`, `gcf/custom.go`, `gcf/lib/common.go`, `gcf/lib/dataflow_launcher.go` and `CsvImport.java`. See [Import automation](bigtable-import/import-automation.md).*

## What it does today, and what it does not

App paths in this section start at `dataweaver/apps/web/src/` for Data Weaver and `narratives/src/` for Narratives.

**Working**

- Data Weaver: questions, tables, notes, charts and comparisons on a canvas (`app/api/query/route.ts`, `components/scopes/atlas/`).
- Data Weaver: export and import of the full canvas (`store/serialization.ts`).
- Narratives: chat, saved sessions, a metrics dashboard and branding. It needs a Data Commons server and an agent service that are not in this repository.
- Cloud Functions: base, branch and custom imports (`gcf/base.go`, `gcf/custom.go`).

**Built but not used, or not finished**

- The six export formats in the export menu are placeholders, marked with a TODO (`components/scopes/atlas/components/in_front_of_canvas/export/options.ts`).
- No code here calls `app/api/combine/route.ts`.
- `server/config/index.ts` reads an image model setting that nothing uses.
- `api/dc_observations.ts` in Narratives is imported only by its test.
- Narratives reads `navigation` and `footer_text` from branding, but no component shows them (`hooks/use_branding.ts`).

**Not there**

- Saved Data Weaver work between visits. Export the canvas to keep it.
- A step that tells the serving layer that a table is ready. `gcf/base.go` has a TODO for it.
- Bigtable node scaling in `gcf/`, although its README describes it.
- Tests for Data Weaver, and a CI file that lints or tests either front end.

## Where the docs are wrong

- For the front-end guides, see [UI conventions and tokens](data-weaver/ui-conventions-and-tokens.md#where-the-documents-are-out-of-date).
- For the import READMEs, see [Import automation](bigtable-import/import-automation.md). The package comment in `gcf/lib/common.go` has the same old function names.
- The header comment in `narratives/src/api/dc_observations.ts` says that charts use it. They do not.

## If you change this, also change that

See [Changes that need care](operations/checks-and-traps.md#changes-that-need-care). Also:

- **A chart style:** the list in `dataweaver/apps/web/src/server/steps/parse_query.ts` and the prompt in `dataweaver/apps/web/src/server/config/skills/parse_query.md`.
- **A Narratives view:** the route in `narratives/src/app.tsx` and the tab in `narratives/src/config/nav_config.ts`.
- **The folder rules** in `gcf/custom/layout.go`: the expected layouts in `gcf/custom/layout_test.go`. For the manifest, the expected files are in `gcf/custom/test_data/`.

## When something fails

Quiet failures are in [Checks and traps](operations/checks-and-traps.md#failures-that-look-like-something-else). These give a message:

| Symptom | Likely cause | Look in |
| --- | --- | --- |
| "GEMINI_API_KEY environment variable is not set" | The key is missing from the app's `.env.local` | `dataweaver/apps/web/src/server/clients/gemini.ts` |
| "Place skipped" | A tool call failed or reached its limit, the model reply was unusable, or no variable or place ID was found | `dataweaver/apps/web/src/app/api/query/route.ts`, `dataweaver/apps/web/src/server/steps/data_discovery.ts` |
| "This file was exported from version ..." | The export has another `STATE_VERSION` | `dataweaver/apps/web/src/store/serialization.ts` |
| "tempLocation is not set in environment" | A Flex Template was launched without that setting | `gcf/lib/dataflow_launcher.go` |
| "Mix of TMCF/CSV and data MCF are not supported" | One table folder holds both kinds | `gcf/custom/layout.go` |
| The Dataflow job fails on a row | The value has a comma, so the line does not split into two parts. The table and `launched.txt` stay behind, so fix the data, then follow [Load a table again](bigtable-import/import-automation.md#recipes) | `CsvImport.java` |

## Tests that protect behavior

- `gcf/custom/layout_test.go`, `gcf/custom/manifest_test.go` and `gcf/custom/controller_trigger_test.go`: folder layout, manifest and topic name. `cloudbuild.test.yaml` runs them.
- `narratives/src/hooks/use_hash_route.test.ts` and `narratives/src/api/dc_observations.test.ts`: routes and observation helpers. Run them with `npm test`.

Data Weaver has none.
