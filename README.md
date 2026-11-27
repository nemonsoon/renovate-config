# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for the repositories under `nemonsoon`.

## Presets

| Preset | File | What it does |
| --- | --- | --- |
| `github>nemonsoon/renovate-config` | `default.json` | Extends `config:best-practices`, raises updates on weekends in the Asia/Tokyo time zone, and groups all minor and patch updates into one pull request. Major updates open as separate pull requests. |
| `github>nemonsoon/renovate-config:automerge` | `automerge.json` | Automerges minor and patch updates once every status check passes. Packages still on 0.x are excluded. |

`config:best-practices` also waits until an npm package version is three days old, pins GitHub Actions to commit digests, pins devDependencies, and runs lock file maintenance weekly.

## Usage

Repositories whose default branch does not deploy anything:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>nemonsoon/renovate-config", "github>nemonsoon/renovate-config:automerge"]
}
```

Repositories that deploy on every push to the default branch keep the base preset only, so each update is merged by hand:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>nemonsoon/renovate-config"]
}
```

Renovate only automerges when status checks exist and pass. A repository without CI keeps its pull requests open.
