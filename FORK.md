# About this fork

This repository is a fork of [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents) (MIT). It builds a team product on top of Pixel Agents while staying in step with upstream.

## Branches

| Branch            | Purpose                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------- |
| `main`            | An exact mirror of upstream `main`. Never commit to it; the sync workflow fast-forwards it. |
| `product`         | Our work. Default branch. Feature branches start here and merge back here.                  |
| `sync/upstream-*` | Opened by the sync workflow: upstream merged into `product`, checked, waiting for review.   |

## How syncing works

`.github/workflows/upstream-sync.yml` runs every Monday (and on demand from the Actions tab):

1. Fast-forwards `main` to upstream `main`.
2. Merges upstream into a new `sync/upstream-<date>-<sha>` branch cut from `product`.
3. Runs install, build, type check, lint and tests.
4. Opens a pull request into `product` with the results (older sync PRs are closed as superseded).
5. On merge conflicts, opens an issue listing the files instead.

Merge sync PRs with a **merge commit**, never squash or rebase, so upstream history stays intact and the next merge stays small.

### One-time setup

1. Settings → General → Default branch: `product` (scheduled workflows only run from the default branch).
2. Actions tab: enable workflows for this fork.
3. Add a secret `SYNC_TOKEN`: a fine-grained personal access token for this repo with Contents, Pull requests, Issues and Workflows set to read and write. Without it, syncs that include changes to upstream's `.github/workflows/` are rejected by GitHub.

## Contributing a feature upstream

Generic, free features (an agent inspector, a new agent provider, a small extension hook) go upstream as well as into `product`. Paid features (cloud, team view, billing, admin) stay in our own code.

1. **Branch from `main`**, not `product`: `git switch -c upstream/<feature> origin/main`. Both upstream and `product` then start from the same commits.
2. **Open the upstream PR** from that branch, following upstream's `CONTRIBUTING.md` and PR title rules.
3. **Merge the same branch into `product`** so we can ship it now.
4. **Add a row to `UPSTREAM_PATCHES.md`** with the upstream PR link and status `open`.
5. **During review**, push requested changes to the same branch and merge it into `product` again, so the two copies never drift.
6. **Once upstream merges it**, the next sync brings their version in. If the sync PR conflicts on those files, take upstream's version (or revert our copy on `product` just before the sync). Then delete the row from `UPSTREAM_PATCHES.md`.
7. **If upstream rejects it or it stalls**, mark the row `carried`, keep the change small, or move it into our own extension folder.

Until upstream accepts a contribution, don't build paid features on its exact shape; review can change names and interfaces.

## Rules that keep merges painless

- Put our code in new folders (for example `ext/`, `cloud/`, or a new provider under `server/src/providers/hook/<id>/`) and plug in through upstream's boundaries: `HookProvider`, `MessageTransport`, `StateAdapter`, `TerminalAdapter`, external asset directories.
- When an upstream file must change, keep the change to a small hook or export, mark it with `// FORK:` and add it to `UPSTREAM_PATCHES.md`.
- Offer those hooks back upstream as pull requests; each one accepted is a patch we no longer carry.
- Never hand-edit `core/src/messages.ts`; protocol additions go in `core/asyncapi.yaml` and are regenerated.
