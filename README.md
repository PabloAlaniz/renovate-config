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
| Minor and patch | One pull request for all of them, merged when the checks pass ([`non-major.json`](non-major.json)) |
| Before 1.0 | Minor and patch updates of 0.x packages arrive in a pull request of their own and wait for review |
| Majors | Wait for a tick in the repository's Dependency Dashboard issue; packages that move together arrive in one pull request ([`groups.json`](groups.json)) |
| Runtimes | A new Python or Node version waits for a tick too, whatever its version number says |
| Security | Fixes for a known vulnerability open at once and merge themselves |
| Lockfiles | Refreshed on the first day of each month, merged when the checks pass |
| Own packages | Taken as soon as they are published; minor and patch merge themselves ([`own-packages.json`](own-packages.json)) |
| Commits | `chore(deps): …`, so they never cut a release on their own |

Nothing merges itself unless the repository's checks pass: Renovate does the
merge itself once they are green, so a repository without checks gets pull
requests only.

Security fixes rely on GitHub's Dependabot alerts being on for the repository.

## Presets

| Preset | Extends as |
|---|---|
| Everything above | `github>PabloAlaniz/renovate-config` |
| Families only | `github>PabloAlaniz/renovate-config:groups` |
| Minor and patch in one batch | `github>PabloAlaniz/renovate-config:non-major` |
| Own packages only | `github>PabloAlaniz/renovate-config:own-packages` |
| No pull request when the checks pass | `github>PabloAlaniz/renovate-config:branch-automerge` |

`branch-automerge` is opt-in, added after the default preset. Updates that merge
themselves then go straight to the base branch and a pull request opens only
when the checks fail. It needs checks that run on pushes to `renovate/**`
branches, and a base branch that takes direct pushes.

## Private packages

Rules for packages from a private registry belong in the repository or
organisation that owns them, together with the registry credentials
(`hostRules`). Nothing private is named here.

## Check a change

```bash
npx --yes --package renovate@latest -- renovate-config-validator --strict default.json groups.json non-major.json own-packages.json branch-automerge.json
```

## License

MIT
