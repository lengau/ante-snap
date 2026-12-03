<h1 align="center">
  <img src="snap/gui/icon.png" alt="ante" width="128" />
  <br />
  ante
</h1>

<p align="center"><b>This is the snap for <a href="https://github.com/AntigmaLabs/ante">Ante</a></b>, <i>“A ghost in your shell. One Rust binary coding agent for any model.”</i> It works on Ubuntu, Fedora, Debian, and other major Linux distributions.</p>

<p align="center">
  <a href="https://snapcraft.io/ante">
    <img alt="ante" src="https://snapcraft.io/ante/badge.svg" />
  </a>
  <a href="https://snapcraft.io/ante">
    <img alt="ante" src="https://snapcraft.io/ante/trending.svg?name=0" />
  </a>
</p>

<p align="center">Published for <img src="https://raw.githubusercontent.com/anythingcodes/slack-emoji-for-techies/gh-pages/emoji/tux.png" align="top" width="24" /> with 💝 by Snapcrafters</p>

## Install

```bash
sudo snap install ante --classic
```

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-white.svg)](https://snapcraft.io/ante)

([Don't have snapd installed?](https://snapcraft.io/docs/core/install))

### Release channels

| Channel | Command | Description |
| :--- | :--- | :--- |
| `stable` | `sudo snap install ante --classic` | Latest stable release (default) |
| `candidate` | `sudo snap install ante --classic --channel=candidate` | Release candidates ahead of `stable` |

To switch channels on an existing installation:

```bash
sudo snap refresh ante --channel=candidate
```

## Confinement

The `ante` snap uses `classic` confinement because Ante is an interactive coding agent that executes shell commands, invokes host toolchains (such as `git`, `cargo`, `python`, and `tmux`), runs MCP servers, and manages configuration under `~/.ante`.

## Upstream Syncing and Builds

- **Upstream source**: [`AntigmaLabs/ante`](https://github.com/AntigmaLabs/ante) prebuilt release binaries for `amd64` and `arm64`, distributed under the [Ante Binary Preview Terms](https://github.com/AntigmaLabs/ante/blob/main/BINARY-TERMS.md).
- **Version syncing**: [`.github/workflows/sync-version-with-upstream.yaml`](.github/workflows/sync-version-with-upstream.yaml) runs hourly (and via manual dispatch) using `snapcrafters/ci/sync-version` to check the latest release tag from `AntigmaLabs/ante` and update `version` in `snap/snapcraft.yaml`.
- **Launchpad / Snapcraft builds**: Snap packages are built by Launchpad from this repository and published to the Snap Store. See [`CI.md`](CI.md) for details.

## Upstream

| [![Antigma Labs](https://avatars.githubusercontent.com/AntigmaLabs?s=128)](https://github.com/AntigmaLabs/ante) |
| :---: |
| [AntigmaLabs/ante](https://github.com/AntigmaLabs/ante) |

If you have any questions, [post in the Snapcraft forum](https://forum.snapcraft.io).
