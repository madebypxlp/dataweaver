---
type: Workflow
title: Bigtable import automation
description: How files in Cloud Storage trigger Go Cloud Functions that create Bigtable tables, launch Dataflow and start custom imports, and how the job signals completion.
tags: [gcf, bigtable, dataflow, pubsub, terraform]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-cbcf4916dcb2178f9bcec814
    resource: repo://bigtable_automation/java/dataflow/src/main/java/org/datacommons/dataflow/CsvImport.java
  - id: openwiki-source-7a0c705f7bfca84958b22532
    resource: repo://bigtable_automation/terraform/main.tf
  - id: openwiki-source-8e66b1dc915392b51a958bb3
    resource: repo://bigtable_automation/terraform/variables.tf
  - id: openwiki-source-5aeffdcbeae2d91677317521
    resource: repo://gcf/base.go
  - id: openwiki-source-581d99169a482aa7ce6e1b19
    resource: repo://gcf/custom.go
  - id: openwiki-source-18305a7289712f9fcba2f940
    resource: repo://gcf/custom/handler.go
  - id: openwiki-source-114a1b48a925c8c6cbf37d21
    resource: repo://gcf/custom/layout.go
  - id: openwiki-source-0c2a4b7cec3194da2a0f96d6
    resource: repo://gcf/custom/local/deploy.sh
  - id: openwiki-source-d0386ccb7f88ab7122b50db2
    resource: repo://gcf/custom/manifest.go
  - id: openwiki-source-2f39abea13b55bef57063661
    resource: repo://gcf/lib/dataflow_launcher.go
  - id: openwiki-source-b591e466c969b8bcd6ff53ae
    resource: repo://gcf/README.md
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Bigtable import automation

Two folders work together. `gcf/` holds the Cloud Functions. `bigtable_automation/` holds the Dataflow job and Terraform. Cloud Storage files act as signals between the steps.

## Two functions

| Entry point | File | Used for | Settings |
| --- | --- | --- | --- |
| `BaseController` | `gcf/base.go` | Base and branch caches | `gcf/base/gcp/config/` |
| `CustomController` | `gcf/custom.go` | Custom Data Commons projects | `gcf/custom/gcp/config/` |

`gcf/README.md` calls these `ProdBTImportController` and `PrivateBTImportController`. Those names are not in the code.

## Loading a cache

1. An outside job writes `<control>/<table>/init.txt`. The folder name becomes the Bigtable table name.
2. The function stops if `launched.txt` is already there.
3. It creates the Bigtable table with one column family, `csv`. It tries three times, waiting a minute after each failure.
4. It launches the Dataflow job, which reads `cache.csv*` from the data folder for that table.
5. It writes `launched.txt`.
6. The Dataflow job loads the rows and writes `completed.txt`.
7. That file triggers the function again. It only writes a log line.

If the launch or the `launched.txt` write fails, the function deletes the table and returns the error. The entry point turns the error into a panic so that error reporting picks it up.

Take care with these cases:

- If the table is made but its column family is not, the empty table stays. Each retry then fails because the table exists. Delete it first.
- If only the `launched.txt` write fails, the table is deleted while the Dataflow job is already running.
- The functions time out after 300 seconds, and the table retries can use three minutes of that.

The READMEs say the function also raises and lowers the number of Bigtable nodes. No code in `gcf/` does this. Some config files still have `nodesHigh` and `nodesLow`, which the Go code does not read. The Terraform setup uses Bigtable autoscaling.

The base function ignores events outside its `controlPath`. The custom function has no such setting. It takes the root from the file's own path, so `<root>/control/<table>/init.txt` reads `<root>/cache/<table>/cache.csv*`. The import service is told to use `<root>/internal/cache` and `<root>/internal/control`, which fits the same rule with `<root>/internal` as the root.

## Starting a custom import

`CustomController` also reacts to a file whose path ends in `/internal/control/trigger.txt`:

1. List every object under `<root>/data`.
2. Build a layout of imports and tables from the folder names (`layout.go`).
3. Build a manifest from the layout and any `provenance.json` files (`manifest.go`).
4. Write it to `<root>/internal/config/config.textproto`.
5. Publish a Pub/Sub message with the paths to `controllerTriggerTopic`.

An error in this flow ends the process with `log.Fatalf`, not with the panic used elsewhere.

The service that reads the message is not in this repository. `gcf/custom/README.md` gives a different trigger path; the code uses the one above.

### Folder rules

```text
<root>/data/provenance.json
<root>/data/<import>/provenance.json
<root>/data/<import>/<schema>.mcf
<root>/data/<import>/<table>/<name>.tmcf
<root>/data/<import>/<table>/<name>.csv
<root>/data/<import>/<table>/<name>.mcf
```

- A table is either one TMCF file with CSV files, or MCF files. A full TMCF and CSV set plus MCF files is an error, and so is a second TMCF file.
- Both kinds of `provenance.json` are optional. If present, the root one must have a `url` and an import's must have a `name`.
- Put at most one MCF table folder in each import. With several, only the last by name is kept, with no warning.
- Do not put a folder such as `data_old` beside `data`. Files are listed by the prefix `<root>/data`, so its files are read as an extra import.
- A table folder with neither complete set is dropped.
- More than five CSV or MCF files become one wildcard.
- Files at other depths are ignored with a log line.
- The import group name is the root folder name with only letters and digits, cut to 20 characters. Two long names with the same start get the same group name.

## The Dataflow job

`CsvImport.java` splits each line on commas. It expects exactly two parts, a key and a value, so a value with a comma throws an error. The code logs it and throws it again; it does not skip the row. Expect the job to fail and `completed.txt` not to be written. It writes `completed.txt` only after all Bigtable writes finish.

A template path that ends in `.json` launches as a Flex Template and needs `tempLocation`. Any other path launches as a Classic Template. See the recipe below for a new parameter.

## Recipes

**Add a Dataflow parameter.**

1. Add the getter and setter to `CloudBigtableOptions.java`, or to `BigtableCsvOptions` in `CsvImport.java`.
2. Add it to `csv2bt-template-metadata.json`.
3. Pass it in both `launchFromFlexTemplate` and `launchFromClassicTemplate` in `gcf/lib/dataflow_launcher.go`.
4. Publish the template under a new version before you deploy the functions. See [Builds and deploys](../operations/builds-and-deploys.md#dataflow-template).

**Add a function setting.** Read it with `os.Getenv`, then add it to each config file in `gcf/base/gcp/config/` or `gcf/custom/gcp/config/`. Add it to `gcf/custom/local/deploy.sh` or the variable loop in `gcf/base/local/deploy.sh`, and to `environment_variables` in `bigtable_automation/terraform/main.tf`. Terraform does not read the YAML files.

**Change the folder rules or the manifest.** Edit `layout.go` or `manifest.go` in `gcf/custom/`, then the expected files in `gcf/custom/test_data/`. Run `go test ./...` in `gcf/`.

**Load a table again.** Delete `launched.txt` and the old Bigtable table, then write `init.txt` again.

## Terraform

`bigtable_automation/terraform/` sets up one custom project: the function, its permissions and, if `enable_bigtable_instance` is true, a Bigtable instance. That option is off by default. Setting it back to false, or running `destroy`, removes the instance and its tables. The command in the README uses `-auto-approve`, so run `terraform plan` first. The function source is a zip of `gcf/`. State uses a Cloud Storage backend whose settings are not in the file. `variables.tfvars` holds placeholders to replace. The Pub/Sub topic is fixed in `main.tf`, not a variable.

## Run it locally

- `gcf/base/local/deploy.sh flex` starts the base function on port 8080. `gcf/base/local/test.sh init` sends a fake event.
- `gcf/custom/local/deploy.sh` starts the custom function. `trigger.sh` sends a fake trigger. The README names a `test.sh`, which does not exist there.
- Always pass `flex` to the base script. Without it the script reads `local.yaml`, which has no `tempLocation`, `appProfileID` or `maxNumWorkers`, and the launch fails.

A local function acts on real cloud resources. In the custom script the `isLocal` line is commented out, so a trigger writes to the real bucket and publishes a real message. Set `isLocal` to `true` to write the manifest to a local file and stop there. It does not protect the `init.txt` path.

See [Builds and deploys](../operations/builds-and-deploys.md) for release steps and [Checks and traps](../operations/checks-and-traps.md) for silent failures.
