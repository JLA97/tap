# Technical Design: Default browser start to headless

## Architecture & Boundaries

All browser lifecycle behavior lives in `src/browser.js`; CLI flag parsing, validation, and structured exit handling live in `src/cli.js`; machine-readable discovery lives in `src/schema.js`; startup/recovery hints live in `src/browser.js`, `src/cli.js`, `src/doctor.js`, and `src/setup.js`.

## Contracts & Data Flow

### 1. Shared Browser Start Command Constant (`src/browser.js`)

- Rename `HEADLESS_BROWSER_START_COMMAND` to `BROWSER_START_COMMAND = 'tap browser start'`.
- Export `BROWSER_START_COMMAND` and reuse it in:
  - `src/browser.js` (`formatBrowserStatus`)
  - `src/cli.js` (`browser status` failure `suggestions`, `cdp_unreachable` failure `suggestion`)
  - `src/doctor.js` (`runDoctor` Chrome/CDP failure `suggestions`)
  - `src/setup.js` (`formatSetupResult` next-steps text)

### 2. CLI Flag Parsing & Conflict Validation (`src/cli.js`)

Add a small helper `parseBrowserLaunchFlags(rest, command)` used by both `browser start` and `browser restart`:

- Allowed flags: `['headed', 'headless']` via `parseBooleanFlags()`.
- `--foreground` is no longer in `allowed`, so it exits with `EXIT_USAGE` (`2`) and `code: 'unknown_option'`.
- If `options.headed && options.headless`, call `fail(...)` with:
  - `code: 'conflicting_options'`
  - `exitCode: EXIT_USAGE` (`2`)
  - `suggestion: 'Use tap browser <cmd> for headless mode, or tap browser <cmd> --headed for a visible window.'`

### 3. Browser Launch Behavior & Output Shape (`src/browser.js`)

In `startBrowser(options = {})`:

- Determine mode: `const headed = Boolean(options.headed); const headless = !headed;`
- When `current.ok` (`alreadyRunning: true`):
  - If `headed` is true, return:
    ```js
    {
      alreadyRunning: true,
      ...current,
      suggestion: 'Agent Chrome is already running. Run: tap browser restart --headed to open a visible window.',
    }
    ```
  - Otherwise return `{ alreadyRunning: true, ...current }`.
- Chrome spawn arguments:
  - Always pass `--remote-debugging-port=...`, `--user-data-dir=...`, `--no-first-run`, `--no-default-browser-check`.
  - If `headless`, append `--headless=new`.
  - Never pass `--start-minimized`.
- JSON return shape on fresh launch:
  ```js
  {
    alreadyRunning: false,
    endpoint,
    chrome,
    profile,
    headless,
    configuredProfile: config.chromeProfile,
  }
  ```
  (`minimized` is removed since the minimized headed mode is removed.)
- `formatBrowserStart(result)`:
  - When `alreadyRunning`, print `formatBrowserStatus(result)` and append `result.suggestion` if present.
  - Otherwise print `Mode: ${result.headless ? 'headless' : 'headed'}`.

### 4. Help & Schema Alignment (`src/browser.js`, `src/schema.js`)

- `browserHelp('start')` / `browserHelp('restart')`:
  - Usage: `tap browser <start|restart> [--headed] [--headless]`
  - Explicitly state Chrome runs headless by default; `--headed` opens a visible window; `--headless` is explicit/default.
- `MANAGEMENT_COMMANDS['browser start']` and `MANAGEMENT_COMMANDS['browser restart']` in `src/schema.js`:
  - Description notes `(headless by default)`.
  - Args list `headed` and `headless` booleans; remove `foreground`.

### 5. Docs, Bundled Skill, Specs & Version (`0.1.8`)

- Update `README.md` and `README.zh.md`: routine startup uses `tap browser start` (headless by default); login/interactive workflows use `tap browser start --headed` (or `tap browser restart --headed` if already running); remove `--foreground` and minimized-by-default prose.
- Update `skills/tap-adapter-author/SKILL.md`: note `tap browser start --headed` / `tap browser restart --headed` when manual site login is required, keeping `tap browser start` for normal sessions (`src/bundled-skills.js` embeds it automatically).
- Update `.trellis/spec/core/directory-structure.md`, `.trellis/spec/core/error-handling.md`, and `.trellis/spec/core/local-runtime.md`.
- Bump version `0.1.7` → `0.1.8` across `package.json`, `package-lock.json`, and `npm/package.json` (`version` + `optionalDependencies`).

## Compatibility & Trade-offs

- **Breaking changes**: default startup flips from headed-minimized to headless, `--foreground` is removed, and `minimized` is removed from `startBrowser()` JSON output. Acceptable in `0.1.x` per user decision (`0.1.8`).
- **Backward compatibility preserved**: `--headless` remains accepted as a no-op so existing callers and 0.1.7 prompts do not break.
- **Unrelated dirty files**: `.trellis/.template-hashes.json` and `.agent/` were already dirty before this task and must remain untouched.
