---
type: Operations
title: Builds and deploys
description: How each part is built and released according to the scripts and Cloud Build files, which variables each needs, and what the repository does not define.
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
| Go tests | `cloudbuild.test.yaml` | none |
| Custom functions | `cloudbuild.deploy.yaml`, or `gcf/custom/gcp/deploy.sh` by hand | One Google Cloud project per config file |
| Base functions | `gcf/base/gcp/deploy.sh` by hand | Base and branch cache functions |
| Dataflow template | Maven and `gcloud` commands in its README | Template bucket |
| Narratives | `npm run build` makes `dist/` | No deploy file in the repository |

## Data Weaver

The Dockerfile has three stages. It installs from the lockfile without running scripts, generates tokens, builds, and copies the Next.js standalone output into the runtime image. The app runs as a non-root user on port 8080.

Both release paths build an image tagged with a commit SHA and deploy it to the same Cloud Run service. The service refuses unauthenticated calls and sits behind Identity-Aware Proxy. It is the only Data Weaver environment in the files.

- `cloudbuild.dataweaver.yaml` expects the repository root as its build context.
- `deploy.sh` can run from anywhere. It builds locally first if `pnpm` is installed. It tags the image with the last commit but uploads the working folder, so uncommitted changes can ship under an old SHA. Commit first.

Three values come from Secret Manager: `TLDRAW_LICENSE_KEY`, `DATA_COMMONS_API_KEY` and `GEMINI_API_KEY`. The optional overrides are listed in [Query pipeline](../data-weaver/query-pipeline.md).

### Prompt files in the image

The server reads prompts and service defaults from `src/server/config` at run time, relative to the working folder. The image contains only the standalone and static output. `next.config.ts` does not list these files, so they reach the image only if the Next.js build traces them. After you add a prompt file or move the folder, run the built image and ask a question.

## Cloud Functions

`cloudbuild.deploy.yaml` deploys three of the eight custom projects that have a config file. The rest, and both base functions, need a manual run:

```bash
./gcf/custom/gcp/deploy.sh <project-id>
./gcf/base/gcp/deploy.sh base
./gcf/base/gcp/deploy.sh branch
```

The scripts need `gcloud` and `yq`. The custom script checks that its argument matches `projectID` in the config file of that name. To add a project, add a YAML file named after it.

`gcf/README.md` gives `./base/custom/deploy.sh` and `private/*.yaml`. Neither exists. Use the paths above.

The functions run on the `go116` runtime and `go.mod` declares Go 1.16. The Cloud Build test step uses the `golang` image without a version, so tests can run on a different Go release from production.

Settings are plain YAML values passed as environment variables:

- Both: `projectID`, `instance`, `cluster`, `dataflowTemplate`, `tempLocation`, `maxNumWorkers`
- Base only: `dataPath`, `controlPath`, `appProfileID`
- Custom only: `bucket`, `controllerTriggerTopic`, `skipNamesInSvgCache`, `processCapacitor`, `isLocal`

The deploy script also reads `gcfSA`, the service account.

## Dataflow template

The version appears in `pom.xml`, in the README commands and in every config file's template path. Change them together. `test.sh` builds and runs a test template in a separate project.

## Narratives

`npm run build` writes static files. Comments in the code mention an nginx image and a deployed backend, but this repository has no Dockerfile or build config for the app. The dev proxy does not apply to a build, so the host must serve `/api`, `/agent` and `/tools` on the same origin.

See [Import automation](../bigtable-import/import-automation.md) and [Checks and traps](checks-and-traps.md).
