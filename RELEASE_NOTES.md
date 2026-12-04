# Home Assistant 2026.12.0 — ReadyStack release `2026.12.0-CE-ubuntu24.04-r1`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:35d675dd96598689a6840f624272b558380eb30fa3539d1fa7ffc9681e99f22a` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:a589707433b307d390408f366a5987d6ed1c7a7ac6d12bbb1553cae7a071bc43` [`TARGET_DIGEST.txt`].
- **Upstream:** Home Assistant 2026.12.0 built from upstream's published release artifact https://pypi.org/project/homeassistant/2026.12.0/; its source is `2026.12.0` of https://github.com/home-assistant/core — upstream notes: https://github.com/home-assistant/core/releases/tag/2026.12.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `homeassistant`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2026.11.3-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version 2026.11.3 → 2026.12.0.
- This release moves Home Assistant from 2026.11.3 to 2026.12.0, a release of upstream's newer 2026.12.x line. Upstream's release notes list what changed: https://github.com/home-assistant/core/releases/tag/2026.12.0

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `homeassistant` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:a589707433b307d390408f366a5987d6ed1c7a7ac6d12bbb1553cae7a071bc43`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /manifest.json` (200), `GET /api/onboarding` (200); the suite checks nothing else.

## Known issues

- None recorded.

## Defects fixed

- 22 problems found before release and fixed before it shipped (22 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

