# Home Assistant 2026.11.2 — ReadyStack release `2026.11.2-CE-ubuntu24.04-r3`

Generated 2026-11-24 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:bf2f9f007a4c253e5cc20ffb671e09887b021a0a0592b0ce9807bb7abcbd8505` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:c4bb2f2b3722097e6a6123b7a658f29bc631353e5957226004b0d28e1653bf8e` [`TARGET_DIGEST.txt`].
- **Upstream:** Home Assistant 2026.11.2 built from upstream's published release artifact https://pypi.org/project/homeassistant/2026.11.2/; its source is `2026.11.2` of https://github.com/home-assistant/core — upstream notes: https://github.com/home-assistant/core/releases/tag/2026.11.2 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `homeassistant`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2026.11.2-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (2026.11.2); ReadyStack rebuild.
- Home Assistant 2026.11.2 is unchanged from the release this supersedes (2026.11.2-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libssh-4 moves from 0.10.6-2ubuntu0.5 to 0.10.6-2ubuntu0.6 (USN-9187-1); libssh-gcrypt-4 moves from 0.10.6-2ubuntu0.5 to 0.10.6-2ubuntu0.6 (USN-9187-1). Settings, ports and data volumes are those of 2026.11.2-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-11-24)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `homeassistant` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:c4bb2f2b3722097e6a6123b7a658f29bc631353e5957226004b0d28e1653bf8e`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /manifest.json` (200), `GET /api/onboarding` (200); the suite checks nothing else.

## Known issues

- None recorded.

## Defects fixed

- 3 problems found before release and fixed before it shipped (3 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

