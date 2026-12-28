# action-semantic-release

Composite GitHub Action that fully automates version management, changelog generation, and release publishing based on [conventional commits](https://www.conventionalcommits.org/).

## How It Works

The action analyzes your commit history since the last release, determines the next version number based on commit types, generates release notes, creates a Git tag, and publishes a GitHub Release — all in a single step.

## Quick Start

```yaml
- uses: b1e90ff/action-semantic-release@v1
  with:
    github-token: ${{ inputs.token }}
```

### Branch Protection / Elevated Permissions

When your default branch has protection rules, provide a separate token with bypass permissions:

```yaml
- uses: b1e90ff/action-semantic-release@v1
  with:
    github-token: ${{ inputs.token }}
    push-token: ${{ inputs.release-token }}
```

### Monorepo

Release each module independently:

```yaml
- uses: b1e90ff/action-semantic-release@v1
  with:
    github-token: ${{ inputs.token }}
    enable-monorepo: true
```

Modules are the directories matched by `module-pattern` that carry a `package.json` or a `Chart.yaml`. Each one gets its own independent version and changelog. The default `*` covers modules directly below the root; a repository that groups them needs the pattern spelled out:

```yaml
    enable-monorepo: true
    module-pattern: "charts/*"
```

A Helm chart needs no `package.json`: one is generated from the chart name for the duration of the release and removed again, so it reaches neither a commit nor a chart archive. The git tag stays `<name>-v<version>`, with the name taken from `Chart.yaml`.

Set `generate-package-json: false` where the files are committed on purpose — a module missing one then fails instead of quietly getting a generated stub. `module-markers` decides what counts as a module, so other ecosystems can be discovered by whatever file they carry.

### Consuming Outputs

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    outputs:
      published: ${{ steps.rel.outputs.new_release_published }}
      version: ${{ steps.rel.outputs.new_release_version }}
    steps:
      - id: rel
        uses: b1e90ff/action-semantic-release@v1
        with:
          github-token: ${{ inputs.token }}

  deploy:
    needs: release
    if: needs.release.outputs.published == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Shipping ${{ needs.release.outputs.version }}"
```

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `github-token` | **yes** | — | Token for GitHub API access |
| `push-token` | no | `github-token` | Write token for release commits and tags |
| `ref` | no | `''` | Branch or tag to check out |
| `dry-run` | no | `false` | Analyze commits without publishing |
| `extra-plugins` | no | `''` | Additional plugins (whitespace-separated) |
| `node-version` | no | `24` | Node.js version |
| `npm-registry-scope` | no | `''` | npm scope for private registry auth |
| `npm-registry-url` | no | `https://npm.pkg.github.com` | npm registry URL |
| `checkout-repository` | no | `true` | Skip checkout if already done |
| `enable-monorepo` | no | `false` | Independent per-module releases |
| `module-pattern` | no | `*` | Glob of directories to search for modules, e.g. `charts/*` |
| `module-markers` | no | `package.json,Chart.yaml` | File names that mark a directory as a module; globs allowed |
| `generate-package-json` | no | `true` | Write a `package.json` from `Chart.yaml` for the release; off requires a committed one |
| `retry-on-remote-ahead` | no | `false` | Fast-forward to the remote branch and release its tip, commits the run did not check out included (up to 2 retries, single-package releases). A retry fails if any root `.releaserc*` or `release.config.*` file (except the action's own default copy) has uncommitted, non-ignored changes. When off, nothing is released once the branch has moved on |

## Outputs

| Name | Description |
|------|-------------|
| `release_tag` | Git tag (e.g., `v2.1.0`) |
| `new_release_published` | `true` when a version was published |
| `new_release_version` | Version string without prefix (e.g., `2.1.0`) |
| `release_type` | `major`, `minor`, or `patch` |

## Configuration

### Full Override

Drop any standard semantic-release config file in your repo root (`.releaserc.js`, `.releaserc.json`, `release.config.cjs`, etc.) and the action will use it instead of the built-in default.

### Plugin Overrides (recommended)

To extend the built-in config without replacing it, create a `.releaserc-config.json` in your repo root. Plugins defined here are merged with the defaults — you only specify what you need to change.

```json
[
  ["@semantic-release/exec", {
    "prepareCmd": "sed -i 's/^version:.*/version: ${nextRelease.version}/' Chart.yaml"
  }],
  ["@semantic-release/git", {
    "assets": ["Chart.yaml"]
  }]
]
```

Built-in plugins (`commit-analyzer`, `release-notes-generator`, `exec`, `git`, `github`) are merged — your config overrides their options. Any other plugin in the array is added as an extra.

In monorepo mode the resolved config is copied into each module before it is released; a module that ships its own keeps it.

## Conventional Commits Quick Reference

| Prefix | Bump |
|--------|------|
| `feat:` | minor |
| `fix:`, `perf:`, `chore:`, `refactor:`, `revert:` | patch |
| `feat!:`, `fix!:`, or footer `BREAKING CHANGE:` | **major** |

## Pinning

```yaml
uses: b1e90ff/action-semantic-release@v1   # tracks latest v1.x
uses: b1e90ff/action-semantic-release@v1.3.0  # exact version
```
