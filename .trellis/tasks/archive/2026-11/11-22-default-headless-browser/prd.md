# Default browser start to headless

## Goal

Make `tap browser start` and `tap browser restart` launch agent Chrome in headless mode (`--headless=new`) by default, with an explicit `--headed` flag for interactive login and debugging, so agents cannot accidentally open visible browser windows by omitting `--headless`.

## Background

- In `src/browser.js:30,59,122-126` and `src/cli.js:249,264`, `tap browser start` and `tap browser restart` currently default to headed minimized (`--start-minimized`) and accept `[--headless] [--foreground]`.
- Even with recovery hints updated in `0.1.7` to recommend `tap browser start --headless` (`src/browser.js:8,196`, `src/cli.js:242,594`, `src/doctor.js:49`, `src/setup.js:49`), agents still occasionally invoke `tap browser start` without `--headless`.
- `startBrowser()` in `src/browser.js:101-103` returns `{ alreadyRunning: true, ...current }` immediately when CDP is reachable, which can hide why no visible window opens if a user runs `--headed` while headless Chrome is already running.

## Requirements

- Default `tap browser start` and `tap browser restart` to headless mode (`--headless=new`), removing the `headed minimized` (`--start-minimized`) intermediate mode.
- Add `--headed` on `tap browser start` and `tap browser restart` to launch a normal visible Chrome window.
- Remove `--foreground` cleanly from `tap browser start` and `tap browser restart` (passing `--foreground` exits with code `2` and `code: "unknown_option"`).
- Keep `--headless` accepted as an explicit backward-compatible no-op; reject conflicting `--headed` + `--headless` combinations with exit code `2` (`code: "conflicting_options"`).
- When `tap browser start --headed` runs while CDP is already reachable (`alreadyRunning: true`), include clear guidance suggesting `tap browser restart --headed`.
- Simplify browser startup/recovery suggestions in `tap browser status`, `tap doctor`, `tap setup`, and adapter `cdp_unreachable` errors back to `tap browser start`.
- Update `tap schema` (`src/schema.js:18-35`), `tap browser <cmd> --help`, `README.md`, `README.zh.md`, `skills/tap-adapter-author/SKILL.md`, and `.trellis/spec/core/{directory-structure,error-handling,local-runtime}.md` to reflect the headless default and `--headed` flag.
- Prepare patch version `0.1.8` in `package.json`, `package-lock.json`, and `npm/package.json` (plus `optionalDependencies`), verified with local `bun run build`, `bun run build:npm`, and dry-run packaging checks.

## Acceptance Criteria

- [x] `tap browser start` and `tap browser restart` launch Chrome with `--headless=new` (without `--start-minimized`) and report `headless: true` in JSON output.
- [x] `tap browser start --headed` and `tap browser restart --headed` launch Chrome without `--headless=new` or `--start-minimized` and report `headless: false`.
- [x] `tap browser start --headless` and `tap browser restart --headless` continue to succeed in headless mode.
- [x] Passing `--foreground` exits with code `2` and `code: "unknown_option"` on stderr.
- [x] Passing both `--headed` and `--headless` exits with code `2` and `code: "conflicting_options"` on stderr.
- [x] Running `tap browser start --headed` while CDP is already reachable returns `alreadyRunning: true` with a `suggestion` pointing to `tap browser restart --headed`.
- [x] Unreachable CDP in `tap browser status`, `tap doctor`, and browser-backed adapters (`cdp_unreachable`), as well as `tap setup` text output, suggest `tap browser start`.
- [x] `tap schema browser start`, `tap schema browser restart`, and `tap browser <start|restart> --help` reflect headless-by-default, `--headed`, and backward-compatible `--headless`, with no `--foreground`.
- [x] `README.md`, `README.zh.md`, `skills/tap-adapter-author/SKILL.md`, and `.trellis/spec/core/` are synchronized with no stale `--foreground` or `--start-minimized` contract text.
- [x] `package.json`, `package-lock.json`, `npm/package.json` (and `optionalDependencies`) all align at `0.1.8`; `bun run build`, `bun run build:npm`, wrapper `--version`, and `npm pack --dry-run` pass.

## Out of Scope

- Publishing `0.1.8` to npm, triggering GitHub Actions publish workflows, or pushing commits to remote.
- Changing Chrome profile path (`~/.chrome-automation-profile`), default CDP endpoint (`http://127.0.0.1:9222`), or background CDP tab creation (`Target.createTarget`).
- Automated test framework setup (validation uses manual/scripted CLI verification per `.trellis/spec/core/quality-guidelines.md`).

## Release Verification

- `bcba53c` contains the default-headless browser startup change, `--headed` flag, `--foreground` removal, docs/skill/spec updates, and version bump to `0.1.8`, pushed to `main`.
- [Publish npm #45003241406](https://github.com/JLA97/tap/actions/runs/45003241406) succeeded on `macos-15` for all four packages (`@leolee812/tap`, `@leolee812/tap-darwin-arm64`, `@leolee812/tap-darwin-x64`, `@leolee812/tap-linux-x64`).
- All four packages report metadata HTTP `200`, `latest: "0.1.8"`, and tarball range HTTP `206` on `https://registry.npmjs.org/`.
- A fresh empty-cache Apple Silicon install from `@leolee812/tap@0.1.8` passed: `tap --version` returns `tap 0.1.8`, unreachable `tap browser status` exits `4` suggesting `tap browser start`, and `tap schema browser start` exposes `headed` and `headless`.
