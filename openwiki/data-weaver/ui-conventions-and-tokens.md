---
type: Reference
title: Data Weaver UI conventions and tokens
description: Component layers, design token generation, styling helpers and the lint rules that enforce them, with places where the docs and the code differ.
tags: [data-weaver, design-tokens, scss, linting, conventions]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-27T00:41:04.869Z
sources:
  - id: openwiki-source-64aad3226e7c18c3f2b10af6
    resource: repo://dataweaver/apps/web/next.config.ts
  - id: openwiki-source-9723f83bada221c22b0e6aec
    resource: repo://dataweaver/apps/web/src/components/elements/card/chart/chart.tsx
  - id: openwiki-source-448807d834555dd6668d8865
    resource: repo://dataweaver/apps/web/src/components/elements/card/text.tsx
  - id: openwiki-source-af8fa2d5a87d2b30b8063394
    resource: repo://dataweaver/apps/web/src/styles/includes.scss
  - id: openwiki-source-13660250a0c43be61d04edf3
    resource: repo://dataweaver/biome.json
  - id: openwiki-source-0fddbc4a5737f57d87279e7c
    resource: repo://dataweaver/FRONTEND.md
  - id: openwiki-source-f6a7033179448ff5a86ed227
    resource: repo://dataweaver/package.json
  - id: openwiki-source-a0e8b9831c51e437a12060d3
    resource: repo://dataweaver/packages/tokens/src/generate.ts
  - id: openwiki-source-ecd97849e557852242515a25
    resource: repo://dataweaver/README.md
generated: { by: "unknown", at: "2026-12-27T00:41:04.869Z" }
---

# Data Weaver UI conventions and tokens

`dataweaver/AGENTS.md` and `dataweaver/FRONTEND.md` hold the full rules. This page covers what you need for a first change, and where those documents differ from the code.

## Component layers

Components live in `dataweaver/apps/web/src/components/`:

- `primitives/`: thin wrappers such as `Link`, icons and `HtmlParsed`.
- `elements/`: reusable parts such as `Button`, `Menu`, `Select` and the cards.
- `scopes/`: one view or feature, such as `page_home` and `atlas`.
- `foundations/`: app-wide providers, such as motion and toasts.

AGENTS.md says elements hold no feature logic. The text and chart cards are an exception: they import the store and Atlas modules. You cannot use them outside the canvas.

## Design tokens

Edit the JSON in `dataweaver/packages/tokens/src/`, then run `pnpm generate:tokens`. The output goes to `dist/`, which Git ignores. Never edit it. `pnpm dev` and `pnpm build` do not generate tokens. Only `pnpm i` and the command above do, so run it after you edit the JSON or pull a change to it.

| Source | Output | Used as |
| --- | --- | --- |
| `colors.json` | `colors.css`, `tokens.ts` | `rgb(var(--color-name))` or `COLORS['name']` |
| `variables.json` | `_tokens.scss`, `tokens.ts` | Breakpoints |
| `eases.json` | `_tokens.scss`, `tokens.ts` | Easing curves |

A colour is a list of three channels, four with alpha, or an alias such as `"$accent"`. An alias to an unknown name stops the generator with an error.

CSS keeps aliases as `var()` references. TypeScript gets fixed values at build time. A theme that overrides a CSS variable at runtime will therefore not change colours read from `COLORS`, such as chart series.

## Styles

- A component with its own styles has a `.module.scss` file beside it. The root class is `.container`.
- `next.config.ts` adds `~/styles/includes` to every Sass module. Do not import it again.
- Pass `tablet`, `laptop` or `desktop` to `breakpoint`. Any other name drops the styles without an error.
- Use the `hover`, `breakpoint`, `prefers-motion` and `screen-reader-only` helpers in place of raw media queries.
- Set variants with `data-*` attributes, not extra classes.
- Use `m.*` from `motion/react`. The provider runs in strict mode, which does not allow `motion.*`.

## What lint enforces

`pnpm lint` runs three checks: `tsc` in each package, Biome, and Stylelint on `.scss`. Rules that often catch people:

- no default exports, except in `src/app` and config files
- no `../` imports; use `~/`
- `interface` for object shapes, no `any`, no non-null assertions
- no `console.log`; `warn`, `error` and `info` are allowed
- kebab-case class names, no `!important`, no ID selectors

`pnpm fix` applies Biome's unsafe fixes too. Read the diff afterwards.

## Add or change a colour

1. Edit `packages/tokens/src/colors.json`. Give a component its own token that points at a shared one, such as `"card-new": "$accent"`.
2. Run `pnpm generate:tokens` from `dataweaver/`.
3. Use `rgb(var(--color-card-new))` in SCSS. In TypeScript use `COLORS['card-new']`, also inside `rgb()`.
4. Run `pnpm lint` and `pnpm build`, then look at the page. TypeScript does not check a CSS variable name.

## Where the documents are out of date

- `dataweaver/README.md` says the generator writes `tokens.css`. It writes `colors.css`.
- `FRONTEND.md` says the typography mixins are in `~/styles/typography.module.scss` and need their own `@use`. They are in `styles/includes/_typography.module.scss`, and `styles/includes.scss` forwards them, so they are injected already.
- The root conventions ask for `pnpm test`. The Data Weaver workspace has no test script. See [Checks and traps](../operations/checks-and-traps.md).

See [Cards and charts](cards-and-charts.md) for the main components.
