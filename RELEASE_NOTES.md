# Home Assistant 2026.12.0 — ReadyStack release `2026.12.0-CE-ubuntu24.04-r3`

Generated 2026-12-12 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:e5aa4d30a93bcc0378fa55bfa154b77034d39f4a532625ea862111252c5d7f1f` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:545fb9c53535eca5cc1d21ebdee24bb8dc4f187122738a2fa42a7c0f8a6a94b0` [`TARGET_DIGEST.txt`].
- **Upstream:** Home Assistant 2026.12.0 built from upstream's published release artifact https://pypi.org/project/homeassistant/2026.12.0/; its source is `2026.12.0` of https://github.com/home-assistant/core — upstream notes: https://github.com/home-assistant/core/releases/tag/2026.12.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `homeassistant`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2026.12.0-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (2026.12.0); ReadyStack rebuild.
- Home Assistant 2026.12.0 is unchanged from the release this supersedes (2026.12.0-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libxi6 moves from 2:1.8.1-1ubuntu0.1 to 2:1.8.1-1ubuntu0.2 (USN-9756-1). Settings, ports and data volumes are those of 2026.12.0-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-12)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `homeassistant` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:545fb9c53535eca5cc1d21ebdee24bb8dc4f187122738a2fa42a7c0f8a6a94b0`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /manifest.json` (200), `GET /api/onboarding` (200); the suite checks nothing else.

## Known issues

- None recorded.

## Defects fixed

- 7 problems found before release and fixed before it shipped (7 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

