# Home Assistant 2026.11.3 — ReadyStack release `2026.11.3-CE-ubuntu24.04-r1`

Generated 2026-11-27 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/homeassistant:2026.11.3-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:7b7266d03cece7b484759b0d46f3cfe997eb5afc5d25b3005324dca6b322c332` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:d19713296b5fe5fba47c3cc8b9a4d7785c2358e961358427b7ad3c782cbc794c` [`TARGET_DIGEST.txt`].
- **Upstream:** Home Assistant 2026.11.3 built from upstream's published release artifact https://pypi.org/project/homeassistant/2026.11.3/; its source is `2026.11.3` of https://github.com/home-assistant/core — upstream notes: https://github.com/home-assistant/core/releases/tag/2026.11.3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `homeassistant`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2026.11.2-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version 2026.11.2 → 2026.11.3.
- This release moves Home Assistant from 2026.11.2 to 2026.11.3, a newer release of upstream's 2026.11.x line. Upstream's release notes list what changed: https://github.com/home-assistant/core/releases/tag/2026.11.3

## Security status at release (measured 2026-11-27)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `homeassistant` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.11.3-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:d19713296b5fe5fba47c3cc8b9a4d7785c2358e961358427b7ad3c782cbc794c`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /manifest.json` (200), `GET /api/onboarding` (200); the suite checks nothing else.

## Known issues

- None recorded.

## Defects fixed

- 4 problems found before release and fixed before it shipped (4 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.11.3-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

