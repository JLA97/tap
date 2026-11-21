# Recommend headless Chrome startup

## Goal

Recommend starting Chrome without a window when TAP guides users through a browser startup or recovery.

## Background

With CDP unavailable, `tap browser status` exits with code `4` and currently emits `tap browser start` in `suggestions`. Doctor, adapter session errors, and the text setup and status formatters also recommend a browser start command.

## Requirements

- Use `tap browser start --headless` in browser startup and recovery suggestions.
- Document headless startup in the browser recovery and routine automation instructions in both READMEs.
- Publish the fix through the repository's npm workflow as patch version `0.1.7`.

## Acceptance Criteria

- [x] An unreachable CDP endpoint produces the headless command in the JSON suggestions for `browser status` and `doctor`, and in the `cdp_unreachable` error for a browser-backed adapter.
- [x] The text setup and browser status formatters recommend headless startup.
- [x] A healthy CDP endpoint produces a successful `browser status` response with the endpoint and browser identity.
- [x] Both READMEs show the same recovery command and routine automation flow.
- [x] The npm registry lists the main package and all three platform packages at `0.1.7`.
- [x] A fresh install from npm downloads the platform binary and returns the headless recovery command when CDP is unreachable.

## Release Verification

- `ca40ab5` contains the CLI fix and version bump. `2da541e` moves the publish workflow to the `macos-15` ARM64 runner after GitHub retired `macos-14`.
- [The npm publish run](https://github.com/JLA97/tap/actions/runs/44880287432) succeeded for all four packages. Their exact-version registry metadata reports the same SHA-1 checksums as the publish log, and the main package is tagged `latest`.
- The platform tarball URLs returned HTTP `404` during installation verification. The npm client installed the main package and omitted the unavailable optional platform binary.
- The three platform tarball URLs subsequently served range requests with HTTP `206`. A fresh Apple Silicon install from `@leolee812/tap@latest` with an empty cache selected `0.1.7`, installed the ARM64 binary, and returned the headless recovery command.
