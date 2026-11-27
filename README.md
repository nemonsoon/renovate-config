# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for the repositories under `nemonsoon`.

## What the preset does

- Extends `config:best-practices`: waits until an npm package version is three days old, pins GitHub Actions to commit digests, pins devDependencies, and runs lock file maintenance weekly.
- Raises updates, runs lock file maintenance, and automerges only from Friday 22:00 to Saturday 06:00 in the Asia/Tokyo time zone. Anything that breaks is then found on Saturday and can be fixed over the weekend. The window is eight hours long because the hosted app runs each repository about every four hours, and automerge needs one run to open the pull request and a later run to merge it after CI passes.
- Groups all minor and patch updates into one pull request. Major updates open as separate pull requests and are merged by hand.
- Skips major updates of Node.js and `@types/node`. Types newer than the runtime let the type check pass code that uses features the runtime lacks, so the runtime is raised by hand first.
- Automerges minor, patch, pin, digest, and lock file maintenance updates after every status check passes. Packages still on 0.x are excluded because a 0.x minor release may contain breaking changes.

`platformAutomerge` is off so that Renovate itself merges the pull request. Renovate then checks that every status check has passed and follows `automergeSchedule`, even when the repository has no branch protection rules.

A repository without status checks never automerges. Its pull requests stay open until they are merged by hand.

## Usage

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>nemonsoon/renovate-config"]
}
```
