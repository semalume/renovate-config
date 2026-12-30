# renovate-config

Org-wide Renovate configuration for the Semalume fleet. It extends
[`riboseinc/renovate-config`](https://github.com/riboseinc/renovate-config)
and registers the dependency ecosystems the fleet uses: Rust/Cargo, Ruby/Bundler,
Python (`pip_requirements` / `pep621`), npm/TypeScript, and GitHub Actions.

## Usage

Repositories reference the shared config from their own `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>semalume/renovate-config"]
}
```

A repository may add its own `packageRules` on top of the preset for local
overrides (pinned floors, ignored majors, ...). Repo-level configuration is
merged after the preset.

## What the preset sets

- `extends`: `github>riboseinc/renovate-config` (the fleet base).
- `enabledManagers`: `cargo`, `bundler`, `pip_requirements`, `pep621`,
  `npm`, `github-actions`.
- one grouped `packageRules` entry per ecosystem (clean grouped update PRs).
- GitHub Actions are pinned to immutable commit SHAs (with the version tag kept as a comment) except `ruby/setup-ruby`, which stays on the owner-preferred `v1` tag.
- `automerge: false`: Renovate opens proposals only. Merging — and every
  version/release decision — stays with the repository owners. No auto-merge
  or version-bump powers are configured here.

## No secrets, no environment-specific configuration

The preset contains public dependency metadata only — no tokens, no
repository-specific paths, no environment settings. Secrets live in each
repository's Actions secrets, never here.

## Validation

`.github/workflows/validate.yml` checks that `default.json` parses as JSON
and carries the `extends`/`enabledManagers` keys on every push and pull request.
