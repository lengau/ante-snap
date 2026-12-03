# CI, Branching, and Launchpad Builds

This document describes how `ante` is built, tested, synced with upstream [`AntigmaLabs/ante`](https://github.com/AntigmaLabs/ante), and released to the Snap Store.

## Branches

| Branch | Purpose |
| :--- | :--- |
| `candidate` (default) | Tracks tagged releases of `AntigmaLabs/ante` (`version:` in `snap/snapcraft.yaml`). |

## Launchpad Builds

Snap packages are built by Launchpad under `~lengau/ante-snap` for `amd64` and `arm64` on `core26`:

| Recipe | Git Ref | Snap Store Channel | Auto-build |
| :--- | :--- | :--- | :--- |
| [`ante-candidate`](https://launchpad.net/~lengau/ante-snap/+snap/ante-candidate) | `refs/heads/candidate` | `candidate` | Enabled |

## GitHub Actions Workflows

| Workflow | Trigger | Runner | Purpose |
| :--- | :--- | :--- | :--- |
| [`.github/workflows/pull-request.yaml`](.github/workflows/pull-request.yaml) | `pull_request`, `workflow_dispatch` | `ubuntu-24.04` | Builds the snap with `canonical/craft-actions/snapcraft/pack` (`test: true`), runs the `spread` suite via [`snapcraft-test.yaml`](snapcraft-test.yaml), and reviews the built snap with `snapcrafters/ci/review-snap`. |
| [`.github/workflows/sync-version-with-upstream.yaml`](.github/workflows/sync-version-with-upstream.yaml) | Hourly (`0 * * * *`), `workflow_dispatch`, PRs touching the workflow | `ubuntu-slim` | Queries the latest `AntigmaLabs/ante` release with `gh release view`, updates `version:` in `snap/snapcraft.yaml`, and pushes to `candidate` using the `DEPLOY_KEY` secret (`Candidate Branch` environment). |
| [`.github/workflows/call-for-testing.yaml`](.github/workflows/call-for-testing.yaml) | Every 30 minutes (`*/30 * * * *`), `workflow_dispatch` | `ubuntu-latest` / `ubuntu-slim` | Runs [`.github/scripts/check_launchpad_builds.py`](.github/scripts/check_launchpad_builds.py) against `~lengau/ante-snap/+snap/ante-candidate` and opens a `testing`-labeled Call for Testing issue once all architectures are built and published to `latest/candidate`. |
| [`.github/workflows/promote-to-stable.yaml`](.github/workflows/promote-to-stable.yaml) | `issue_comment` (`/promote ` on `testing`-labeled issues) | `ubuntu-latest` | Promotes revisions from `candidate` to `stable` via `snapcrafters/ci/promote-to-stable` using `SNAP_STORE_STABLE`. |

## Integration Tests (`snapcraft test`)

Integration tests live under [`spread/general/`](spread/general) and are configured by [`snapcraft-test.yaml`](snapcraft-test.yaml) (using `craft:ubuntu-24.04` and [`spread/.extension`](spread/.extension)):

- `version`: verifies `ante --version`.
- `smoketest`: verifies `ante --version`, `--help`, and subcommand `--help` outputs.
- `doctor`: verifies `ante doctor` and `ante catalog` run cleanly.

To run locally (requires `snapcraft` and LXD):

```bash
snapcraft test
```
