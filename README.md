<h1 align="center">
  <img align="top" width="44" src="https://raw.githubusercontent.com/TerminusDeus/pvpn-next-cli-release/refs/heads/main/assets/logo44.png">
  <span>PVPN-Next CLI Nightly Linux Binary</span>
</h1>

<p align="center">
  <a href="https://github.com/TerminusDeus/pvpn-next-cli-release/releases/latest" target="_blank"><img alt="release" src="https://img.shields.io/github/v/release/TerminusDeus/pvpn-next-cli-release?label=release&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://github.com/TerminusDeus/pvpn-next-cli-release/actions/workflows/release.yml" target="_blank"><img alt="build" src="https://img.shields.io/github/actions/workflow/status/TerminusDeus/pvpn-next-cli-release/release.yml?branch=main&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://gitlab.com/vpn-next-group/pvpn-next-cli" target="_blank"><img alt="upstream" src="https://img.shields.io/badge/upstream-GitLab-FCA121?logo=gitlab&logoColor=white"></a>
</p>

## Overview

GitHub Action that builds scheduled nightly **PVPN-Next CLI** (`pvpn-next`) Linux `x86_64` binaries from source and publishes a **standalone single-file ELF executable** (`pvpn-next-linux-x86_64`) in every GitHub release, so both [`bin`](https://github.com/marcosnils/bin) and [`eget`](https://github.com/zyedidia/eget) detect and update it automatically.

## Why?

PVPN-Next CLI on Linux:
- ❌ Is a Python frontend + Go engine that most users do not want to compile themselves
- ❌ Has no official precompiled Linux binary releases
- ✅ Upstream builds a standalone binary with `make build-linux-bin` (PyInstaller onefile)

This action solves that by:
- Cloning upstream from GitHub (`SMH01-MOD-NEXT/ProtonVPN-Next-CLI`), with [GitLab](https://gitlab.com/vpn-next-group/pvpn-next-cli) as a fallback
- Skipping the build when the upstream `HEAD` commit SHA already matches the commit published in the latest release
- Compiling the Go `pvpn-engine` (Throne-based AmneziaWG engine) and `ciadpi` (ByeDPI) from the pinned submodules
- Bundling the `pvpn_cli` Python package together with the compiled engine and `ciadpi` into a single standalone ELF with PyInstaller
- Verifying the binary runs (`--help`) and publishing it with a SHA256 checksum on a unique non-prerelease tag `v<BASE_VER>-nightly.<YYYYMMDD>+<SHORT_SHA>`, with a summary of all new upstream commits in the release body

## Available Downloads

Each release includes:
- **Standalone binary**: `pvpn-next-linux-x86_64`
- **SHA256 checksum**: `pvpn-next-linux-x86_64.sha256`

> Only Linux `x86_64` is supported. ARM64 and 32-bit builds are not published.

Verify a download with:

```bash
sha256sum -c pvpn-next-linux-x86_64.sha256
```

## Install and Update

### Install with `bin`

Install the latest standalone binary using [`bin`](https://github.com/marcosnils/bin):

```bash
# Install bin
curl -fsSL https://github.com/marcosnils/bin/releases/latest/download/bin-linux-amd64.tar.gz | tar -xz --strip-components=1 -C ~/.local/bin bin

# Install PVPN-Next CLI
bin install -a https://github.com/TerminusDeus/pvpn-next-cli-release

# Update PVPN-Next CLI
bin update pvpn-next-linux-x86_64
```

### Install and update with `eget`

[`eget`](https://github.com/zyedidia/eget) resolves the newest non-prerelease release automatically:

```bash
eget TerminusDeus/pvpn-next-cli-release
```

To keep it updated on every run, add `--template`/`--replace` or simply re-run `eget` after `bin update`.

### Manual install

Download the latest binary from the [releases page](https://github.com/TerminusDeus/pvpn-next-cli-release/releases/latest), verify its checksum, make it executable, and run it:

```bash
chmod +x pvpn-next-linux-x86_64
sudo install -m 755 pvpn-next-linux-x86_64 /usr/local/bin/pvpn-next
pvpn-next guest
```

## Linux Runtime Notes

- The binary is a standalone single-file ELF that bundles the Python runtime, the `pvpn_cli` package, the Go `pvpn-engine`, and `ciadpi` (ByeDPI); no Python installation is required on the target system.
- `iproute2` (`ip` command) must be installed; the engine configures interfaces and routes with it.
- Linux networking operations require `CAP_NET_ADMIN`. For passwordless Desktop/CLI connection management, install the restricted systemd broker once (see upstream [`docs/linux-privileged-service.md`](https://gitlab.com/vpn-next-group/pvpn-next-cli/-/blob/master/docs/linux-privileged-service.md)):

  ```bash
  sudo ./pvpn-next-linux-x86_64 install-service --user "$USER"
  ```

  The broker listens on a protected Unix socket (`/run/pvpn-next-service/control.sock`, `root:pvpn-next`, mode `0660`) and only accepts validated `connect`/`disconnect` operations — no `NOPASSWD` sudo/doas rule is needed or recommended.
- Without the broker (or as root), the CLI falls back to the normal interactive `sudo`/`doas` password flow for connect/disconnect.

## Upstream

Source: [SMH01-MOD-NEXT/ProtonVPN-Next-CLI](https://github.com/SMH01-MOD-NEXT/ProtonVPN-Next-CLI) (fallback: [gitlab.com/vpn-next-group/pvpn-next-cli](https://gitlab.com/vpn-next-group/pvpn-next-cli)). PVPN-Next CLI is an unofficial cross-platform CLI client for PVPN with a custom Go AmneziaWG engine. Licensed GPL-3.0-or-later.

## 📅 Release Status
- **⏳ Last Released On**: 2026-12-31 19:42:00 UTC
- **🔄 Last Run**: 2027-01-01 19:15:29 UTC
