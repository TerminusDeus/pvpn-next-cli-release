---
description: Audit the forked release repo and convert all files for ProtonVPN-Next-CLI nightly precompiled binary releases
---

Audit `TerminusDeus/pvpn-next-cli-release` and convert all workflows, scripts, assets, and documentation for **ProtonVPN-Next-CLI (`pvpn-next`)**.

1. Read `.github/workflows/`, `assets/`, and `README.md`.
2. Inspect `https://github.com/SMH01-MOD-NEXT/ProtonVPN-Next-CLI` (`BUILD.md`, `Makefile`, `PKGBUILD`, `pyproject.toml`, `pvpn-next`) in the terminal to verify how `pvpn-engine` and `pvpn_cli` are built and packaged.
3. Follow the `pvpn-next-release-pipeline` skill to create `.github/workflows/release.yml` with:
   - Scheduled (`cron: '0 */12 * * *'`) and `workflow_dispatch` triggers (`permissions: contents: write`).
   - Primary GitHub (`SMH01-MOD-NEXT/ProtonVPN-Next-CLI`) + fallback GitLab (`https://gitlab.com/vpn-next-group/pvpn-next-cli`) cloning.
   - Commit SHA idempotency check + `git log` commit summary generation.
   - Go `pvpn-engine` compilation + PyInstaller single-binary packaging (`pvpn-next-linux-x86_64` + `.sha256`).
   - Non-prerelease GitHub Release creation with unique `v<BASE_VER>-nightly.<YYYYMMDD>+<SHORT_SHA>` tags so `bin` and `eget` both detect updates.
4. Rewrite `README.md` for `TerminusDeus/pvpn-next-cli-release` with `bin` and `eget` install/update commands and Linux runtime privilege notes.
5. Validate YAML syntax and summarize the changes with `git` push commands.