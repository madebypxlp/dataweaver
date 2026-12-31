---
type: Quickstart
title: dataweaver quickstart
description: What this repository holds, how to run each part, and which wiki page to read for each task.
tags: [quickstart, data-commons, monorepo, routing]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-e5eef0392eb8cc4f37d3f757
    resource: repo://dataweaver/AGENTS.md
  - id: openwiki-source-28b4bbb4f3b47a66bbc66d6f
    resource: repo://dataweaver/apps/web/src/server/clients/dc_api.ts
  - id: openwiki-source-71ac5eaf591cbbe6f55b1ff5
    resource: repo://dataweaver/apps/web/src/server/clients/gemini.ts
  - id: openwiki-source-7571da728d1dbf3f9b60baa8
    resource: repo://dataweaver/apps/web/src/server/clients/mcp.ts
  - id: openwiki-source-f6a7033179448ff5a86ed227
    resource: repo://dataweaver/package.json
  - id: openwiki-source-7160e63fc84b8e43b6f7f4f9
    resource: repo://narratives/vite.config.ts
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# dataweaver quickstart

This repository holds tools built on top of Data Commons, an open knowledge graph of public statistics. The root README calls it "Data Commons Tools" and points at the upstream `datacommonsorg/tools` project. The folder named `dataweaver/` is one of four parts, not the whole repository.

## The four parts

| Folder | What it is | Stack |
| --- | --- | --- |
| `dataweaver/` | Data Weaver: ask a question, get tables, notes and charts as cards on an infinite canvas | Next.js, React, tldraw, Gemini, pnpm workspace |
| `narratives/` | Front end for Custom Data Commons instances: chat, metrics dashboard, embedded tools | Vite, React, Tailwind, npm |
| `gcf/` | Cloud Functions that load cache files into Bigtable and start custom imports | Go |
| `bigtable_automation/` | The Dataflow job the functions launch, and Terraform for a custom instance | Java, Terraform |

The two front ends do not share code. `gcf/` and `bigtable_automation/` work together: the function launches a Dataflow template built from the Java code, and Terraform zips `gcf/` as its function source.

## Run Data Weaver

Run these from `dataweaver/`:

```bash
nvm use
corepack enable
pnpm i
pnpm dev
```

- `pnpm i` runs the `prepare` script, which generates the design tokens. The app does not compile without them. After you edit the token files, run `pnpm generate:tokens`.
- Put `GEMINI_API_KEY` and `DATA_COMMONS_API_KEY` in `dataweaver/apps/web/.env.local`, which Git ignores. Next.js loads env files from the app folder, not from `dataweaver/`. Questions fail without either key.
- `TLDRAW_LICENSE_KEY` is passed to the canvas. All variables are in [one table](operations/builds-and-deploys.md#environment-variables).

## Run Narratives

Run these from `narratives/`:

```bash
npm install
npm run dev
```

The dev server uses port 3000. It proxies to two services that are not in this repository: a Data Commons backend (`BACKEND_URL`) and an agent service (`AGENT_URL`). Without them the page loads with default branding, but chat and charts fail.

## Run the Go tests

```bash
cd gcf
go test ./...
```

## Where to go by task

| Task | Page |
| --- | --- |
| Change how a question is parsed, searched or answered | [Query pipeline](data-weaver/query-pipeline.md) |
| Change prompts, or add a stream event or pipeline step | [Query pipeline](data-weaver/query-pipeline.md) |
| Change canvas behaviour, history, saved state, import or export | [Canvas and state](data-weaver/canvas-and-state.md) |
| Add a chart style or a card type | [Cards and charts](data-weaver/cards-and-charts.md) |
| Add a colour, or change breakpoints or shared UI | [UI conventions and tokens](data-weaver/ui-conventions-and-tokens.md) |
| Add a view, stream field or branding field, or change the metrics dashboard | [Narratives app](narratives/narratives-app.md) |
| Change cache loading, custom imports, a Dataflow parameter or Terraform | [Import automation](bigtable-import/import-automation.md) |
| Find an environment variable, add a custom project, or build and deploy anything | [Builds and deploys](operations/builds-and-deploys.md) |
| Check a change before review, or debug a silent failure | [Checks and traps](operations/checks-and-traps.md) |
| See what is unfinished, or debug a failure | [Current state](current-state.md) |

## Read before you edit

- `FRONTEND_CONVENTIONS.md` at the root covers both front ends. A project folder may override it, but must say so.
- `dataweaver/AGENTS.md` and `dataweaver/FRONTEND.md` are the local rules for Data Weaver.
- The root `README.md` tells contributors to fork `datacommonsorg/tools` and branch from `master`. `CONTRIBUTING.md` asks for a signed Contributor License Agreement, and for an issue before a large change. `.github/` has a pull request template.
