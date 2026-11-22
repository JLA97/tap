# Implementation Plan: Default browser start to headless

## Ordered Checklist

1. **Core runtime (`src/browser.js`)**
   - Rename `HEADLESS_BROWSER_START_COMMAND` → `BROWSER_START_COMMAND = 'tap browser start'`.
   - Update `browserHelp('start')` and `browserHelp('restart')` to `[--headed] [--headless]` with headless-by-default description.
   - Update `startBrowser(options)` to default to `--headless=new`, open normal headed Chrome when `options.headed` is true, remove `--start-minimized` and `minimized`, and return `suggestion` when `alreadyRunning && options.headed`.
   - Update `formatBrowserStatus()` and `formatBrowserStart()`.
2. **CLI dispatch & recovery hints (`src/cli.js`, `src/doctor.js`, `src/setup.js`)**
   - Add `parseBrowserLaunchFlags(rest, command)` in `src/cli.js` allowing `['headed', 'headless']` and rejecting `--headed` + `--headless` with `code: 'conflicting_options'` (`EXIT_USAGE`).
   - Update imports and usages from `HEADLESS_BROWSER_START_COMMAND` to `BROWSER_START_COMMAND` in `src/cli.js`, `src/doctor.js`, and `src/setup.js`.
3. **Command schema (`src/schema.js`)**
   - Update `MANAGEMENT_COMMANDS['browser start']` and `MANAGEMENT_COMMANDS['browser restart']` descriptions and `args` (`headed`, `headless`; remove `foreground`).
4. **Docs & bundled skill (`README.md`, `README.zh.md`, `skills/tap-adapter-author/SKILL.md`)**
   - Replace `--foreground` examples with `--headed`, update recovery commands to `tap browser start`, and update browser runtime prose in both READMEs.
   - Clarify `--headed` / `restart --headed` for login preparation in `skills/tap-adapter-author/SKILL.md`.
5. **Specs (`.trellis/spec/core/`)**
   - Sync `directory-structure.md`, `error-handling.md`, and `local-runtime.md`.
6. **Version bump (`0.1.8`)**
   - Update `package.json`, `package-lock.json`, and `npm/package.json` (`version` + `optionalDependencies`) from `0.1.7` to `0.1.8`.

## Validation Commands

1. **CLI flag, schema, help, and error checks** (using unreachable `TAP_CDP_ENDPOINT=http://127.0.0.1:1` and isolated `HOME` / fake `TAP_CHROME_PATH` script):
   - Verify `tap browser start` spawns Chrome with `--headless=new` (no `--start-minimized`) and outputs `headless: true` (no `minimized`).
   - Verify `tap browser start --headed` spawns Chrome without `--headless=new` or `--start-minimized` and outputs `headless: false`.
   - Verify `tap browser start --headless` spawns Chrome with `--headless=new` and outputs `headless: true`.
   - Verify `tap browser restart`, `tap browser restart --headed`, and `tap browser restart --headless`.
   - Verify `tap browser start --foreground` and `tap browser restart --foreground` exit `2` with `code: "unknown_option"`.
   - Verify `tap browser start --headed --headless` and `tap browser restart --headed --headless` exit `2` with `code: "conflicting_options"`.
   - Verify `tap browser start --headed` against a local mock CDP server returns `alreadyRunning: true` with `suggestion` mentioning `tap browser restart --headed`, while bare `tap browser start` returns `alreadyRunning: true` without that suggestion.
   - Verify `tap browser status`, `tap doctor`, `tap setup` (text formatter / output), and a browser-backed adapter `cdp_unreachable` error suggest `tap browser start`.
   - Verify `tap schema browser start`, `tap schema browser restart`, and `tap browser <start|restart> --help`.
2. **Build & npm distribution checks**:
   - `bun run build` and `./tap --version` (`tap 0.1.8`)
   - `bun run build:npm`
   - `node npm/run.js --version` (`tap 0.1.8`)
   - `HOME=/tmp/tap-verify-npm node npm/run.js setup --force`
   - `npm pack --dry-run` in `npm/` and `npm/platforms/tap-{darwin-arm64,darwin-x64,linux-x64}` (using isolated cache dir)
   - Verify no stale `0.1.7`, `--foreground`, `--start-minimized`, or `HEADLESS_BROWSER_START_COMMAND` remains in target files.

## Rollback Points

- Keep code/docs/spec/version edits localized; do not commit or publish until checks pass and the user approves the commit plan in Phase 3.4.
- Never touch pre-existing dirty files (`.trellis/.template-hashes.json`, `.agent/`).
