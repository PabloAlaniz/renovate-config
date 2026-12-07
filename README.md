# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets: one set of rules for
every repository, instead of one configuration per repository.

## Use it

Add a `renovate.json` to the repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>PabloAlaniz/renovate-config"]
}
```

Anything the repository sets after `extends` wins over the preset.

## What it does

| Rule | Behaviour |
|---|---|
| Batches | Pull requests open on Monday before 9:00 (Buenos Aires), five at most per repository |
| Release age | A release is taken once it is three days old |
| Families | Packages that move together arrive in one pull request ([`groups.json`](groups.json)) |
| Majors | Wait for a tick in the repository's Dependency Dashboard issue |
| Dev tooling | Minor and patch updates of development dependencies merge themselves |
| Security | Fixes for a known vulnerability open at once and merge themselves |
| Lockfiles | Refreshed on the first day of each month |
| Own packages | Taken as soon as they are published; minor and patch merge themselves ([`own-packages.json`](own-packages.json)) |
| Commits | `chore(deps): …`, so they never cut a release on their own |

Nothing merges itself unless the repository's checks pass: a repository
without checks gets pull requests only.

Security fixes rely on GitHub's Dependabot alerts being on for the repository.

## Presets

| Preset | Extends as |
|---|---|
| Everything above | `github>PabloAlaniz/renovate-config` |
| Families only | `github>PabloAlaniz/renovate-config:groups` |
| Own packages only | `github>PabloAlaniz/renovate-config:own-packages` |

## Private packages

Rules for packages from a private registry belong in the repository or
organisation that owns them, together with the registry credentials
(`hostRules`). Nothing private is named here.

## Check a change

```bash
npx --yes --package renovate@latest -- renovate-config-validator --strict default.json groups.json own-packages.json
```

## License

MIT
