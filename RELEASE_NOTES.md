# Home Assistant 2026.12.0 — ReadyStack release `2026.12.0-CE-ubuntu24.04-r2`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:8de886a90ea750e5f68bd1f2ac0a8281c378df4d0e39b50ca3be544d81e78320` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:953304ea10da6e8946741bdeb074ab73b5d14e79e20b14058ff7c60be333c818` [`TARGET_DIGEST.txt`].
- **Upstream:** Home Assistant 2026.12.0 built from upstream's published release artifact https://pypi.org/project/homeassistant/2026.12.0/; its source is `2026.12.0` of https://github.com/home-assistant/core — upstream notes: https://github.com/home-assistant/core/releases/tag/2026.12.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `homeassistant`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2026.12.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (2026.12.0); ReadyStack rebuild.
- Home Assistant 2026.12.0 is unchanged from the release this supersedes (2026.12.0-CE-ubuntu24.04-r1); this release rebuilds it. Changes: CPython moves from 3.14.10 to 3.14.11 (retiring the 3.14.10 CVE-2026-119170 patch); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.9 (CVE-2026-141595, UBUNTU-CVE-2026-139881, UBUNTU-CVE-2026-141595, UBUNTU-CVE-2026-141596, ...); libicu74 moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (UBUNTU-CVE-2025-5222, USN-9584-1). Settings, ports and data volumes are those of 2026.12.0-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `homeassistant` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:953304ea10da6e8946741bdeb074ab73b5d14e79e20b14058ff7c60be333c818`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /manifest.json` (200), `GET /api/onboarding` (200); the suite checks nothing else.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-09).

## Defects fixed

- 18 problems found before release and fixed before it shipped (18 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

