# Provenance — Home Assistant (`2026.12.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/home-assistant/core
- Upstream release: `2026.12.0` (commit `7574142344f54a1d052918c7ecb7c5172f2a7dcb`), the source revision of the release artifact this image is built from
- Release artifact: https://pypi.org/project/homeassistant/2026.12.0/; the build installs it
- Source tree: `bb5884174b1be09a85a67587bbb3e82bcbfe5389591b21b0fa7437937e40af33` over 31318 files [`docs/provenance/SOURCE_TREE_HASH.json`] — upstream's tree at that revision, cloned for the licence and Community Edition audit; the image is not built from it
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-python`; base image `ubuntu:24.04`
- Compiled with `--network=none` from the vendored upstream release artifact, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796768877` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r2` — index digest `sha256:8de886a90ea750e5f68bd1f2ac0a8281c378df4d0e39b50ca3be544d81e78320` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:953304ea10da6e8946741bdeb074ab73b5d14e79e20b14058ff7c60be333c818` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.12.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 21 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 2, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 6, files the vendor stage downloads 1, pins in the kit's dockerfiles 4, readystack's build engine 2, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-homeassistant-2026.12.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-homeassistant-2026.12.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/homeassistant/trail/2026.12.0-CE-ubuntu24.04-r2.

