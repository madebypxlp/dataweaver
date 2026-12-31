<!-- OPENWIKI:START -->
The source wins over this file and the wiki. If they disagree, follow the source, tell the person, and correct the page in the same pull request.

After two failed attempts at the same problem, stop. Say what you tried and ask.

## Where code is

| Area | Path |
| --- | --- |
| Data Weaver layout and rules | `dataweaver/AGENTS.md` |
| Data Weaver question flow | `dataweaver/apps/web/src/server/`, `dataweaver/apps/web/src/app/api/` |
| Data Weaver canvas, store | `dataweaver/apps/web/src/components/scopes/atlas/`, `dataweaver/apps/web/src/store/` |
| Design tokens | `dataweaver/packages/tokens/src/` |
| Narratives | `narratives/src/` |
| Import functions | `gcf/` |
| Dataflow job | `bigtable_automation/java/dataflow/` |
| Terraform | `bigtable_automation/terraform/` |

## Commands that work

- `dataweaver/`: `nvm use`, `corepack enable`, `pnpm i`, `pnpm dev`. Check with `pnpm lint` and `pnpm build`. There is no test script.
- `narratives/`: `npm install`, `npm run dev`. Check with `npm run lint` and `npm test`.
- `gcf/`: `go test ./...`
- No CI file checks either front end, so run the checks yourself.

## Code rules

- Data Weaver: named exports except in `src/app` and config files, no `../` imports, `interface` for object types, no `any`, no `!` assertion (`dataweaver/biome.json`).
- Data Weaver styles: kebab-case classes, no `!important`, no ID selectors (`dataweaver/stylelint.config.mjs`).
- Name front-end files in snake_case, except inside the Next.js `app` folder (`FRONTEND_CONVENTIONS.md`).
- Narratives: `npm run lint` is a type check only.

## Traps

- Data Weaver keys go in `dataweaver/apps/web/.env.local`, not in `dataweaver/`. `.env.example` does not list them.
- `pnpm dev` and `pnpm build` do not rebuild design tokens. After a change in `dataweaver/packages/tokens/src/`, run `pnpm generate:tokens`.
- `nodeDismissFollowUp` in `dataweaver/apps/web/src/store/store.ts` deletes the question and its cards. Do not use it only to hide a panel.
- A changed shape of `nodes` or `cards` needs a new `STATE_VERSION` in `dataweaver/apps/web/src/store/serialization.ts`, and that makes users' old exports unreadable. Prefer an optional field.
- A chart style that is only partly added gives no error: it is drawn as a line chart, and the prompt refuses people who ask for it by name. Follow all the steps in `openwiki/data-weaver/cards-and-charts.md`.
- Prompt files in `dataweaver/apps/web/src/server/config/skills/` are cached. Restart the server after an edit.
- `dataweaver/deploy.sh` ships uncommitted files under the last commit's tag. Commit first.
- Files in `dataweaver/apps/web/public` are not copied into the image. Add a `COPY` line to the Dockerfile.
- In `narratives/`, streamed text goes to the chat that is open now, not the one that asked. Fix the setters in `narratives/src/hooks/chat_session_context.tsx` before you add new ways to switch chats.
- Rebuilding the Dataflow template without a new version replaces the one that every function config uses. Raise the version first.
- `gcf/` scripts, including the local ones, act on real cloud projects, and the deploy scripts change your default `gcloud` project. Read the config before you run one.
- Pass `flex` to `gcf/base/local/deploy.sh`. The default config cannot launch a job.
- `gcf/README.md` names entry points and paths that do not exist. Use `openwiki/operations/builds-and-deploys.md`.

## Where to look

- Before changing the question flow or prompts, read `openwiki/data-weaver/query-pipeline.md`.
- Before changing the canvas, store or export, read `openwiki/data-weaver/canvas-and-state.md`.
- Before changing Narratives, read `openwiki/narratives/narratives-app.md`.
- Before changing `gcf/` or `bigtable_automation/`, read `openwiki/bigtable-import/import-automation.md`.
- Before a deploy or a new variable, read `openwiki/operations/builds-and-deploys.md`.
- Before a review, read `openwiki/operations/checks-and-traps.md`. For anything else, start at `openwiki/quickstart.md`.
- Read `openwiki/current-state.md` for what is unfinished, what the docs get wrong, and failures.

The wiki describes the commit in `openwiki/.last-update.json`.
<!-- OPENWIKI:END -->
