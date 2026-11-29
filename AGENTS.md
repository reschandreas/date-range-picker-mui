# AGENTS.md

## Project

React date range picker library built on MUI v9, published as `date-range-picker-mui`.
Source lives in `package/src/`; the root holds the canonical `README.md`, screenshot, and a
root `tsconfig.json` used only by IDEs.

## Commands

All npm commands run from `package/` (root has no `package.json`).

- Install: `cd package && npm ci`
- Lint: `npm run lint` (oxlint on `src`)
- Typecheck: `npm run typecheck` (`tsc --noEmit`, uses `package/tsconfig.json`)
- Build: `npm run build` (typecheck then Rollup -> `dist/index.js` + `dist/index.es.js`)
- Publish prep: `npm run copy_publish_files` (copies `../README.md` into `package/README.md`);
  `npm run prepublish` runs build + copy.
- There is no test suite; CI runs only lint and build.

## Toolchain quirks

- Rollup transpiles TS via esbuild (target `es2019`); `tsc` is type-check only. `build` chains
  typecheck before rollup.
- Two tsconfigs: root `tsconfig.json` includes `package/src` with stricter flags (IDE only);
  the real typecheck uses `package/tsconfig.json`. Run typecheck from `package/`, not root, to
  match CI.
- Oxlint config (`package/.oxlintrc.json`): `correctness` + `suspicious` are errors; browser + node
  env; ignores `dist`. Legacy `// eslint-disable-next-line` comments remain in source.
- Engines: Node `>=20.19`, npm `>=10`. CI uses Node `>20.x` for lint/build and `24` for publish.

## Generated artifacts (gitignored)

- `package/dist/` (build output) — do not edit.
- `package/README.md` (copied from root `README.md` during publish) — edit root `README.md` only.

## Architecture

- Entry: `package/src/index.ts` exports `DateRangePicker` (wrapper with click-outside/escape
  handling) and `DateRangePickerComponent` (raw), plus `DateRange` / `DefinedRange` types.
- Components: `DateRangePickerWrapper` (overlay + click-outside), `DateRangePicker` (state/logic),
  `Menu`, `Month`, `Day`, `Header`, `DefinedRanges`, `Markers`.
- Peer deps: `@mui/*` ^9.1.1, `@emotion/*` ^11.14, `date-fns` ^4.1.0, `react` ^19.

## Releases

- Release Please (`.github/workflows/release-please.yml`): currently manual-only via `workflow_dispatch` (push trigger commented out). When run, it opens/updates a release PR that bumps `package/package.json` version and regenerates `CHANGELOG.md`; merging it creates the tag + GitHub Release.
- Release notes depend on Conventional Commits (`feat:`, `fix:`, `chore:`, ...). Non-conventional commits won't appear in changelog/version bumps.
- Publishing (`.github/workflows/publish.yml`) triggers on `release: published`, runs `npm ci && npm run build && npm run copy_publish_files && npm publish` (build was missing before; `prepublish` did not run under npm 10, hence `prepublishOnly`).

## Conventions

- EditorConfig: 2 spaces, LF, 120-char lines; JSON files use 4 spaces.
- Verify changes with `npm run lint && npm run typecheck && npm run build` (from `package/`).