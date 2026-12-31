<!-- OPENWIKI:START -->
## Commands that work

- `dataweaver/`: `nvm use`, `corepack enable`, `pnpm i`, `pnpm dev`. Check with `pnpm lint` and `pnpm build`. There is no test script.
- `narratives/`: `npm install`, `npm run dev`. Check with `npm run lint` and `npm test`.
- `gcf/`: `go test ./...`
- No CI file checks either front end, so run the checks yourself.

## Traps

- Data Weaver keys go in `dataweaver/apps/web/.env.local`, not in `dataweaver/`. `.env.example` does not list them.
- `pnpm dev` and `pnpm build` do not rebuild design tokens. After a change in `dataweaver/packages/tokens/src/`, run `pnpm generate:tokens`.
- `nodeDismissFollowUp` in `dataweaver/apps/web/src/store/store.ts` deletes the question and its cards. Do not use it only to hide a panel.
- A changed shape of `nodes` or `cards` needs a new `STATE_VERSION` in `store/serialization.ts`, and that makes users' old exports unreadable. Prefer an optional field.
- A new chart style falls through to a line chart, and typed requests are refused. Follow all the steps in `openwiki/data-weaver/cards-and-charts.md`.
- Prompt files in `src/server/config/skills/` are cached. Restart the server after an edit.
- `dataweaver/deploy.sh` ships uncommitted files under the last commit's tag. Commit first.
- Files in `dataweaver/apps/web/public` are not copied into the image. Add a `COPY` line to the Dockerfile.
- In `narratives/`, streamed text goes to the chat that is open now, not the one that asked. Fix the setters in `src/hooks/chat_session_context.tsx` before you add ways to switch.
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

The source wins over the wiki. If you change something a wiki page describes, correct that page in the same pull request. The wiki describes the commit in `openwiki/.last-update.json`.
<!-- OPENWIKI:END -->
