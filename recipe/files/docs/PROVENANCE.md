# Provenance — Home Assistant (`2026.11.3-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/home-assistant/core
- Upstream release: `2026.11.3` (commit `92da9f154079459b9e547126f9bd9fce726de16a`), the source revision of the release artifact this image is built from
- Release artifact: https://pypi.org/project/homeassistant/2026.11.3/; the build installs it
- Source tree: `083b0a743aa1bcd1a49a4d52fefa63cefd9ac717488e55378fab540ee2a4ae3b` over 30212 files [`docs/provenance/SOURCE_TREE_HASH.json`] — upstream's tree at that revision, cloned for the licence and Community Edition audit; the image is not built from it
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-python`; base image `ubuntu:24.04`
- Compiled with `--network=none` from the vendored upstream release artifact, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1795576392` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/homeassistant:2026.11.3-CE-ubuntu24.04-r1` — index digest `sha256:7b7266d03cece7b484759b0d46f3cfe997eb5afc5d25b3005324dca6b322c332` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:d19713296b5fe5fba47c3cc8b9a4d7785c2358e961358427b7ad3c782cbc794c` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/homeassistant:2026.11.3-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 21 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 2, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 4, files the vendor stage downloads 2, pins in the kit's dockerfiles 5, readystack's build engine 2, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-homeassistant-2026.11.3-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-homeassistant-2026.11.3-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/homeassistant/trail/2026.11.3-CE-ubuntu24.04-r1.

