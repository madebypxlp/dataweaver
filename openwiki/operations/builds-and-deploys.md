---
type: Operations
title: Builds and deploys
description: How each part is built and released according to the scripts and Cloud Build files, every environment variable in one table, and what the repository does not define.
tags: [operations, deploy, cloud-run, cloud-build, cloud-functions]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-58ffb66a2fa134a9e43f205b
    resource: repo://cloudbuild.deploy.yaml
  - id: openwiki-source-8ff7a2e0cba347e49cf9e023
    resource: repo://cloudbuild.test.yaml
  - id: openwiki-source-64aad3226e7c18c3f2b10af6
    resource: repo://dataweaver/apps/web/next.config.ts
  - id: openwiki-source-991768fc10e87f6d89820fc4
    resource: repo://dataweaver/apps/web/src/server/config/index.ts
  - id: openwiki-source-4ad4c1a84a18caa3f613a4e7
    resource: repo://dataweaver/cloudbuild.dataweaver.yaml
  - id: openwiki-source-365fa1ead0a510d42b0c9c62
    resource: repo://dataweaver/deploy.sh
  - id: openwiki-source-51cea9ce39ac8fb1b65f888c
    resource: repo://dataweaver/Dockerfile
  - id: openwiki-source-61aa21b9cde751ad57075887
    resource: repo://gcf/base/gcp/deploy.sh
  - id: openwiki-source-d11eccb0c3c536c766587a9a
    resource: repo://gcf/custom/gcp/deploy.sh
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Builds and deploys

Everything here comes from scripts and config files in the repository. Cloud Build triggers are not defined in it, so it does not say which branch or event starts a build.

## At a glance

| Part | Build and release | Target |
| --- | --- | --- |
| Data Weaver | `dataweaver/cloudbuild.dataweaver.yaml` or `dataweaver/deploy.sh` | Cloud Run service `dataweaver-dev` |
| Go tests | `cloudbuild.test.yaml` | None |
| Custom functions | `cloudbuild.deploy.yaml`, or `gcf/custom/gcp/deploy.sh` by hand | One Google Cloud project per config file |
| Base functions | `gcf/base/gcp/deploy.sh` by hand | Base and branch cache functions |
| Dataflow template | Maven and `gcloud` commands in its README | Template bucket |
| Narratives | `npm run build` makes `dist/` | No deploy file in the repository |

## Data Weaver

The Dockerfile has three stages. It installs from the lockfile without running scripts, generates tokens, builds, and copies the Next.js standalone output into the runtime image. The app runs as a non-root user on port 8080.

Both release paths build an image tagged with a commit SHA and deploy it to the same Cloud Run service. The deploy flags put it behind Identity-Aware Proxy. It is the only Data Weaver environment in the files.

- `cloudbuild.dataweaver.yaml` must be submitted from the repository root. It tags the image with `$COMMIT_SHA`, which Cloud Build fills in only for builds started by a trigger. For a release by hand use `deploy.sh`.
- `deploy.sh` can run from anywhere. It builds locally first if `pnpm` is installed, and stops if that build fails. It tags the image with the last commit but uploads the working folder, so uncommitted changes can ship under an old SHA. Commit first.

Three values come from Secret Manager: `TLDRAW_LICENSE_KEY`, `DATA_COMMONS_API_KEY` and `GEMINI_API_KEY`. Neither path sets the optional variables, so the service uses the defaults unless someone set them on the service itself. The two files repeat the same deploy flags; change both.

**Go back to an earlier version.** There is no rollback script. Each release leaves an image tagged with its commit, so run the `gcloud run deploy` command from `deploy.sh` with the earlier tag. Do not run the whole script, because it builds a new image. First check that the image is still in Artifact Registry: this repository does not show whether old images are deleted. `deploy.sh` uses the short SHA and `cloudbuild.dataweaver.yaml` the full one. An image from `deploy.sh` can hold uncommitted changes, so its tag does not prove what is in it.

### Packages in the image

The image installs with `--frozen-lockfile`, so commit `dataweaver/pnpm-lock.yaml` with every change to a `package.json`, or the image build fails. A new workspace package also needs its own lines in the Dockerfile: its `package.json` in the first stage and its `node_modules` in the second. Copy the two lines for `packages/tokens`.

### Prompt files in the image

The server reads prompts and service defaults from `src/server/config` at run time, relative to the working folder. The image contains only the standalone and static output. `next.config.ts` does not list these files, so they reach the image only if the Next.js build traces them. After you add a prompt file or move the folder, run the built image and ask a question.

The Dockerfile also does not copy `apps/web/public`. A file put there works in development but is missing from the image until you add a `COPY` line.

## Cloud Functions

`cloudbuild.deploy.yaml` deploys three of the eight custom projects that have a config file. The rest, and both base functions, need a manual run:

```bash
./gcf/custom/gcp/deploy.sh <project-id>
./gcf/base/gcp/deploy.sh base
./gcf/base/gcp/deploy.sh branch
```

The scripts need `gcloud` and `yq`. They also change your default `gcloud` project, so check it before you run anything else. The custom script checks that its argument matches `projectID` in the config file of that name. To add a project, add a YAML file named `<project-id>.yaml` with the same keys as the others, run the script, and add a line to `cloudbuild.deploy.yaml` if Cloud Build should deploy it.

`gcf/README.md` gives `./base/custom/deploy.sh` and `private/*.yaml`. Neither exists. Use the paths above.

The functions run on the `go116` runtime and `go.mod` declares Go 1.16. The Cloud Build test step uses the `golang` image without a version, so tests can run on a different Go release from production.

Every key in a config file is passed to the function as an environment variable. The next section lists the ones the code reads. The custom deploy script also reads `gcfSA`, the service account to run as. `nodesHigh` and `nodesLow` appear in some files, but nothing reads them.

A function is not deployed when its Dataflow template changes, and the reverse. Release them separately.

## Environment variables

Every variable the code reads. "Error" for a function means that each event fails.

| Variable | Part | What it does | When missing |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | Data Weaver | Key for Gemini | Every new question ends in an error |
| `DATA_COMMONS_API_KEY` | Data Weaver | Key for the Data Commons MCP and REST calls | Every data question ends in an error |
| `TLDRAW_LICENSE_KEY` | Data Weaver | Passed to the tldraw canvas at request time | The canvas gets no key. The effect is not visible in the code |
| `DC_API_BASE` | Data Weaver | Data Commons REST base URL | Default in `default_services.json` |
| `DC_MCP_ENDPOINT` | Data Weaver | Data Commons MCP endpoint | Same default file |
| `MODEL_PARSE_QUERY` | Data Weaver | Gemini model that parses the question | Same default file |
| `MODEL_DATA_DISCOVERY` | Data Weaver | Gemini model for the tool loop | Same default file |
| `MODEL_COMPARISON` | Data Weaver | Gemini model for comparisons | Same default file |
| `MODEL_SAFETY` | Data Weaver | Gemini model for the prompt check | Same default file |
| `MODEL_IMAGE` | Data Weaver | Loaded, but no code uses it | No effect |
| `GEMINI_API_VERSION` | Data Weaver | Gemini API version | Same default file |
| `NODE_ENV` | Data Weaver | In production, the build removes console calls except `warn`, `error` and `info` | Set by Next.js and the Dockerfile |
| `PORT`, `HOSTNAME` | Data Weaver image | Where the Next.js server listens | The Dockerfile sets 8080 and all interfaces |
| `BACKEND_URL` | Narratives, development | Proxy target for the Data Commons backend | `http://localhost:8080` |
| `AGENT_URL` | Narratives, development | Proxy target for `/agent` | `http://localhost:5001` |
| `DISABLE_HMR` | Narratives, development | `true` turns off hot reload | Hot reload is on |
| `projectID` | Both functions | Google Cloud project | Error |
| `instance` | Both functions | Bigtable instance | Error |
| `cluster` | Both functions | Checked, then not used | Error |
| `dataflowTemplate` | Both functions | Template path. `.json` means a Flex Template | Error |
| `tempLocation` | Both functions | Temporary folder for Flex Templates | The launch fails. Not needed for a Classic Template |
| `maxNumWorkers` | Both functions | Dataflow worker limit. Only the base files set it | No limit is passed |
| `dataPath` | Base function | Folder that holds the cache files | Error |
| `controlPath` | Base function | Folder that holds the signal files | Error |
| `appProfileID` | Base function | Bigtable app profile for writes | The job uses no named profile |
| `bucket` | Custom function | Bucket to read and write | Error |
| `controllerTriggerTopic` | Custom function | Pub/Sub topic for import requests | Custom imports fail, also with `isLocal` |
| `skipNamesInSvgCache` | Custom function | `true` adds that option to the message | Option left out |
| `processCapacitor` | Custom function | `true` adds that option to the message | Option left out |
| `isLocal` | Custom function | `true` writes the manifest to a local file and sends no message | The real bucket and topic are used |

`dataweaver/.env.example` lists only `NEXT_PUBLIC_SITE_TITLE`. No code reads it. For local work, put the Data Weaver keys in `dataweaver/apps/web/.env.local`.

## Dataflow template

`bigtable_automation/java/dataflow/README.md` has the build commands. They publish to a path with the version in it, and every deployed function config points at that path. Building again without a new version replaces the template that all of them use.

To release a change:

1. Raise the version in `pom.xml`, `test.sh` and both `README.md` files under `bigtable_automation/`, including the build commands.
2. Build and publish the new template.
3. Change the path in the function configs: `gcf/base/gcp/config/`, `gcf/custom/gcp/config/`, `gcf/base/local/local.yaml`, `gcf/custom/local/deploy.sh`, and the default in `bigtable_automation/terraform/variables.tf`.
4. Deploy each function.
5. Search for the old version in `gcf/` and `bigtable_automation/` to be sure none is left. Ignore `gcf/go.sum`.

`test.sh` publishes a separate test template and runs it. Every `run-` option first deletes the table you name in the test Bigtable instance, then makes it again.

## Narratives

`npm run build` writes static files. Comments in the code mention an nginx image and a deployed backend, but this repository has no Dockerfile or build config for the app. The dev proxy does not apply to a build, so the host must serve `/api`, `/agent` and `/tools` on the same origin.

See [Import automation](../bigtable-import/import-automation.md) and [Checks and traps](checks-and-traps.md).
