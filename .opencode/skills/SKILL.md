---
name: pvpn-next-release-pipeline
description: Convert, debug, or update the ProtonVPN-Next-CLI nightly/canary source build, standalone binary packaging, commit summary generation, and GitHub Release workflow.
---

# ProtonVPN-Next-CLI Nightly Binary Release Pipeline

1. **Audit Repo Files**
   - Inspect `.github/workflows/`, `assets/`, and `README.md` and replace all remaining upstream references with **ProtonVPN-Next-CLI (`pvpn-next`)**.

2. **Clone Upstream Source (Primary GitHub + Fallback GitLab) & Check for New Commits**
   - Attempt to clone `https://github.com` into `./upstream`; if that fails, fall back to `https://gitlab.com`.
   - Extract the upstream `HEAD` commit (`FULL_SHA`, `SHORT_SHA`), commit date (`YYYYMMDD`), and base version (`BASE_VER` parsed from `PKGBUILD` `pkgver=` or `pyproject.toml`, defaulting to `1.1.0`):
     ```bash
     PRIMARY_REPO="https://github.com"
     FALLBACK_REPO="https://gitlab.com"

     if git clone --depth=100 "\$PRIMARY_REPO" upstream; then
       SOURCE_USED="\$PRIMARY_REPO"
     else
       git clone --depth=100 "\$FALLBACK_REPO" upstream
       SOURCE_USED="\$FALLBACK_REPO"
     fi

     cd upstream
     FULL_SHA=\$(git rev-parse HEAD)
     SHORT_SHA=\$(git rev-parse --short=7 HEAD)
     BUILD_DATE=\$(date -u +%Y%m%d)
     BASE_VER=\$(grep -m1 '^pkgver=' PKGBUILD | cut -d'=' -f2 | tr -d '[:space:]')
     BASE_VER="\${BASE_VER:-1.1.0}"
     RELEASE_TAG="v\${BASE_VER}-nightly.\({BUILD_DATE}+\){SHORT_SHA}"
     ```
   - **Idempotency & Commit Diff Check**:
     - Query the latest release on `TerminusDeus/pvpn-next-cli-release` via `gh release view --json tagName,body`.
     - Extract the previously built commit SHA from the latest release tag (`+<SHA>`) or body (`Upstream Commit: <SHA>`).
     - If `PREV_SHA` equals `SHORT_SHA` (or `FULL_SHA` prefix), exit `0` cleanly without building.
     - Otherwise, generate `COMMIT_SUMMARY`:
       - If `PREV_SHA` exists in git history (`git cat-file -e "${PREV_SHA}^{commit}"`), run `git log --no-merges --pretty=format:"- %h %s (%an)" "${PREV_SHA}..HEAD"`.
       - Otherwise, capture the most recent 15 commits (`git log -n 15 --no-merges --pretty=format:"- %h %s (%an)"`).

3. **Compile `pvpn-engine` (Go) & Bundle Standalone `pvpn-next-linux-x86_64` Binary**
   - Inspect `BUILD.md`, `Makefile`, `PKGBUILD`, and `pyproject.toml` inside `./upstream` to confirm exact build targets.
   - Build the Go engine (`make build` or `go build` for `pvpn-engine`).
   - Install Python dependencies (`cryptography`, `babel`, etc.) and `pyinstaller` in a clean virtualenv, then bundle the `pvpn-next` Python entrypoint (`pvpn_cli`) together with the compiled `pvpn-engine` binary (`--add-binary "pvpn-engine:."`) and localization/data files into a single standalone ELF binary:
     ```bash
     pyinstaller --onefile --clean \
       --name "pvpn-next-linux-x86_64" \
       --add-binary "path/to/pvpn-engine:." \
       --collect-all pvpn_cli \
       pvpn-next
     ```
   - Verify the resulting `./dist/pvpn-next-linux-x86_64` binary runs `./dist/pvpn-next-linux-x86_64 --help` cleanly on `ubuntu-latest`, generate `pvpn-next-linux-x86_64.sha256`, and compute `BIN_SIZE`.

4. **Publish GitHub Release & Update `README.md`**
   - Create a **standard (non-prerelease)** GitHub release tagged `$RELEASE_TAG` via `gh release create "$RELEASE_TAG"` (do **not** pass `--prerelease`, so `bin` and `eget` always resolve it as the latest release) attaching `pvpn-next-linux-x86_64` and `pvpn-next-linux-x86_64.sha256`.
   - Include `$SOURCE_USED`, `Upstream Commit: ${FULL_SHA}`, `$BIN_SIZE`, and `$COMMIT_SUMMARY` in the release notes.
   - Update `README.md` badges and raw asset links to `TerminusDeus/pvpn-next-cli-release`.
   - Document installation and updates for **both** [`bin`](https://github.com) (`bin install -a https://github.com` and `bin update pvpn-next-linux-x86_64`) and [`eget`](https://github.com) (`eget TerminusDeus/pvpn-next-cli-release`), plus a note on `pvpn-next` privileged socket/root requirements (`sudo` / `docs/linux-privileged-service.md` and `iproute2`).