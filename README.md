# workflow-backups

Shared reusable GitHub Actions workflows. Single source of truth so every repo calls the same tested pipeline instead of carrying divergent copies.

All workflows are exposed via `workflow_call` — wire them up with a small caller file in each repo (see [Examples](#examples)).

## Available Workflows

### `foundry-release.yml` — FoundryVTT module release

Zero-touch releases for FoundryVTT modules. On every push to `main`:

- Reads commit messages since the last release tag and auto-bumps `module.json` version (conventional-commit driven: `feat:` → minor, everything else → patch, `!`/`BREAKING CHANGE` → major)
- Patches the `download` URL in `module.json` to point at the new release asset
- Creates the GitHub release with README excerpt + commit changelog
- Uploads the zip as `module-v{version}.zip` (name matches the manifest URL exactly)
- Commits the bumped manifest back with `[skip ci]`
- Skips cleanly if the computed tag already exists — no duplicate releases, no manual version bumps, ever

Requires `module.json` at repo root with `version` and `download` fields.

### `megalinter.yml` — lint with auto-fix

Runs [MegaLinter](https://github.com/oxsecurity/megalinter) on the changed codebase with `APPLY_FIXES: all`. Auto-fixes are committed back to `main` pushes as `[skip ci]`; PR runs report findings without committing.

### `diagnose-failure.yml` — failure issue tracker

Listens for failed workflow runs and opens or comments on a single `ci-failure`-labeled issue per repo, containing the run link, commit, branch, failed jobs, and the exact steps that failed. Keeps failure history in one place instead of a pile of issue spam.

## Examples

Caller files live in [`examples/`](./examples/) — one 8-line `release.yml` and one `lint.yml` to paste into any FoundryVTT module repo's `.github/workflows/`. They trigger on push/PR and delegate all logic here.

## Using in a new repo

1. Copy `examples/release.yml` (and optionally `examples/lint.yml`) into the repo's `.github/workflows/`
2. Push to `main` — release happens automatically
3. Point FoundryVTT's Install Module at:
   `https://raw.githubusercontent.com/<owner>/<repo>/main/module.json`

## Notes

- This repo must stay **public** — reusable workflows can only be called from public sources on personal accounts
- Caller workflows must declare `permissions: contents: write` for release, plus `issues: write` / `actions: read` for the diagnose job
