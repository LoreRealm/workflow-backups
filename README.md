# workflow-backups

Shared reusable GitHub Actions workflows. Single source of truth so every repo calls the same tested pipeline instead of carrying divergent copies.

All workflows are exposed via `workflow_call` — wire them up with a small caller file in each repo (see [Examples](#examples)).

## Available Workflows

### `audit.yml` — security audit

Audits dependencies for the ecosystems it detects from lockfiles (no configuration needed):

- **Node**: npm, pnpm, or Yarn — the manager and version are auto-detected from the `packageManager` field (exact pin honored) or lockfile format, including Yarn 1 vs Berry
- **Python**: pip-audit against `requirements.txt` or the environment
- **Rust**: cargo-audit via prebuilt binary (fast, no compile)
- `fail-on-high: true` makes high/critical findings fail the job; default is advisory-only
- Emits a non-blocking warning annotation if the detected pnpm major is EOL

Inputs: `fail-on-high`, `node-version`, `warn-outdated`, `timeout-minutes` — all optional with defaults.

> Note: with `fail-on-high: true`, the Python audit fails on *any* reported vulnerability — pip-audit has no severity floor.

### `package.yml` — multi-target ZIP packaging

Packages a directory into a versioned zip, with an optional pre-pack build step:

- Optional `build-command` runs before packaging (Node set up automatically if given)
- Sensible default excludes (`.git`, `.github`, `node_modules` at any depth, logs, `.DS_Store`), overridable via `exclude-patterns`
- Uploads as a workflow artifact suffixed with the run number (no collisions), or skip upload with `upload-artifact: false`

Inputs: `artifact-name`, `source-dir`, `build-command`, `exclude-patterns`, `node-version`, `upload-artifact`, `retention-days`, `timeout-minutes`.

### `foundry-release.yml` — FoundryVTT module release

Zero-touch releases for FoundryVTT modules. On every push to `main`:

- Reads commit messages since the last release tag and auto-bumps `module.json` version (conventional-commit driven: `feat:` → minor, everything else → patch, `!`/`BREAKING CHANGE` → major; capitalization-insensitive)
- Patches the `download` URL in `module.json` to point at the new release asset
- Tags the release at the commit containing the bumped manifest, so the tagged tree matches the published asset
- Creates the GitHub release with README excerpt + commit changelog
- Uploads the zip as `module-v{version}.zip` (name matches the manifest URL exactly)
- Commits the bumped manifest back with `[skip ci]`
- Skips cleanly if the computed tag already exists — no duplicate releases, no manual version bumps, ever

Inputs: `manifest-path` (default `module.json`), `node-version`. Requires the manifest to have `version` and `download` fields.

### `megalinter.yml` — lint with auto-fix

Runs [MegaLinter](https://github.com/oxsecurity/megalinter) on the changed codebase with `APPLY_FIXES: all`. Auto-fixes are committed back to `main` pushes as `[skip ci]`; PR runs report findings without committing.

## Examples

Caller files live in [`examples/`](./examples/) — paste them into any repo's `.github/workflows/` and delegate all logic here. Typical usage:

```yaml
jobs:
  audit:
    uses: <owner>/workflow-backups/.github/workflows/audit.yml@main
  package:
    uses: <owner>/workflow-backups/.github/workflows/package.yml@main
    with:
      artifact-name: my-app
  release:
    uses: <owner>/workflow-backups/.github/workflows/foundry-release.yml@main
```

## Using in a new repo

1. Copy the relevant caller from `examples/` into the repo's `.github/workflows/`
2. Point the `uses:` line at this repo and a stable ref (`@main`, or a `v1` tag once you publish one)
3. For Foundry modules, push to `main` — release happens automatically
4. Point FoundryVTT's Install Module at:
   `https://raw.githubusercontent.com/<owner>/<repo>/main/module.json`

## Notes

- This repo must stay **public** — reusable workflows can only be called from public sources on personal accounts
- Caller workflows inherit this repo's permissions; the release job needs `contents: write` in the caller
- Pin callers to a tag (`@v1`) rather than `@main` for stability once the library settles
- Licensed under [MIT](./LICENSE)
- `diagnose-failure` (auto-filed CI failure issues) is drafted but disabled — it requires `workflow_run` context and needs a redesign before it works as a reusable workflow
