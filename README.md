# renovate-config

[![Validate Renovate presets](https://github.com/hasansezertasan/renovate-config/actions/workflows/validate.yml/badge.svg)](https://github.com/hasansezertasan/renovate-config/actions/workflows/validate.yml)

Shared [Renovate](https://docs.renovatebot.com/) configuration presets for my repositories.

Instead of duplicating Renovate settings in every project, each repo extends the
preset(s) defined here. Change a setting once, and every consuming repo picks it
up on its next Renovate run.

## Usage

In any repo, replace the contents of `renovate.json` (or `.github/renovate.json`)
with:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>hasansezertasan/renovate-config"]
}
```

The bare `github>hasansezertasan/renovate-config` shorthand resolves to
[`default.json`](./default.json) at the root of this repo.

### Per-repo overrides

Add repo-specific settings *after* the preset — later entries win:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>hasansezertasan/renovate-config"],
  "packageRules": [
    { "matchUpdateTypes": ["minor", "patch"], "automerge": true }
  ]
}
```

### Pinning

Pin to a tag or branch for reproducibility:

```json
{
  "extends": ["github>hasansezertasan/renovate-config#v1.0.0"]
}
```

## Presets

| Preset | Reference | Description |
| ------ | --------- | ----------- |
| `default.json` | `github>hasansezertasan/renovate-config` | Base config: `config:recommended`, semantic commits, dependency dashboard, `internal` label, and a `prek.toml` hook-`rev` custom manager (Renovate's built-in pre-commit manager only reads `.pre-commit-config.yaml`). Hook bumps are labeled `prek hook <owner/repo>` in commit/PR titles. |
| `python.json` | `github>hasansezertasan/renovate-config:python` | Extends the base, adds `uv.lock` lock-file maintenance, and `pep621` grouping for dev and non-major runtime updates. It does not set `constraintsFiltering: strict`: Renovate's PEP 440 versioning has no subset check, so strict filtering keeps only releases whose `requires-python` is the exact same string as the project's and silently hides compatible updates. |
| `automerge.json` | `github>hasansezertasan/renovate-config:automerge` | Opt-in. Automerges `patch`, `pin`, `pinDigest` and `digest` updates once every check passes (`platformAutomerge: false`, so Renovate checks the branch status itself). Minor and major updates still need review, and a grouped PR automerges only when every update in it qualifies. Extend it only from repos that have CI: in a repo with no checks, nothing can fail. |

### Automerge (opt-in)

The base presets never automerge: every Renovate PR waits for review. A repo with CI
can opt in to automerging low-risk updates by adding the `automerge` preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>hasansezertasan/renovate-config:python",
    "github>hasansezertasan/renovate-config:automerge"
  ]
}
```

### Python / `uv` projects

The `python.json` preset already extends `default.json`, so reference it alone:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>hasansezertasan/renovate-config:python"]
}
```

## Validation

Every preset is checked in CI by Renovate's official
[`renovate-config-validator`](https://docs.renovatebot.com/config-validation/)
via [`.github/workflows/validate.yml`](./.github/workflows/validate.yml) on each
push and pull request, so a broken preset can't reach `main`. Run it locally too:

```sh
npx --yes --package renovate -- renovate-config-validator --strict default.json python.json automerge.json
```

## Notes

- The Mend Renovate GitHub App must have access to **both** this repo and any repo
  that extends it (automatic if this repo is public).
- This is Renovate's [config presets](https://docs.renovatebot.com/config-presets/)
  mechanism — distinct from GitHub's `.github` community-health-files repo, which
  Renovate does not read.
