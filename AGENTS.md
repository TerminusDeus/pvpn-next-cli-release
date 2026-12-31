# ProtonVPN-Next-CLI Linux Release Rules

- Target `TerminusDeus/pvpn-next-cli-release` to automate scheduled nightly/canary precompiled Linux `x86_64` binary builds of **ProtonVPN-Next-CLI** (`pvpn-next`) from `SMH01-MOD-NEXT/ProtonVPN-Next-CLI` (with `https://gitlab.com/vpn-next-group/pvpn-next-cli` as fallback).
- Publish a standalone single-file ELF binary named `pvpn-next-linux-x86_64` along with `pvpn-next-linux-x86_64.sha256` on a unique, non-prerelease tag (`v<BASE_VER>-nightly.<YYYYMMDD>+<SHORT_SHA>`) so both `bin` and `eget` detect and update releases automatically.
- Skip building if the upstream `HEAD` commit SHA matches the commit SHA already published in the latest GitHub release.
- Include a summary of all new upstream commits (`git log --oneline`) in every GitHub release body.
- Use `${{ secrets.GITHUB_TOKEN }}` inside workflows and never hardcode credentials.