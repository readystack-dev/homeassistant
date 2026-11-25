# Provenance — Home Assistant (`2026.11.2-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/home-assistant/core
- Upstream release: `2026.11.2` (commit `ff5d56b825a0fb66b03d01bc297d49e206cdaba3`), the source revision of the release artifact this image is built from
- Release artifact: https://pypi.org/project/homeassistant/2026.11.2/; the build installs it
- Source tree: `c1a785edd75b001975c1ced4ecd6d4b508a7feb6501145b293f273ce97279c63` over 30209 files [`docs/provenance/SOURCE_TREE_HASH.json`] — upstream's tree at that revision, cloned for the licence and Community Edition audit; the image is not built from it
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-python`; base image `ubuntu:24.04`
- Compiled with `--network=none` from the vendored upstream release artifact, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1795543232` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3` — index digest `sha256:bf2f9f007a4c253e5cc20ffb671e09887b021a0a0592b0ce9807bb7abcbd8505` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:c4bb2f2b3722097e6a6123b7a658f29bc631353e5957226004b0d28e1653bf8e` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 21 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 2, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 4, files the vendor stage downloads 2, pins in the kit's dockerfiles 5, readystack's build engine 2, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-homeassistant-2026.11.2-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-homeassistant-2026.11.2-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/homeassistant/trail/2026.11.2-CE-ubuntu24.04-r3.

