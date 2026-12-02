[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fhomeassistant-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/homeassistant) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/homeassistant)](https://hub.docker.com/r/readystack/homeassistant) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-A%20%2894%25%29-2ea44f)](https://readystack.dev/products/homeassistant) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

# Home Assistant: ReadyStack build kit

The offline build kit for the Docker image `readystack/homeassistant:2026.11.3-CE-ubuntu24.04-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [2026.11.3-CE-ubuntu24.04-r2](https://github.com/readystack-dev/homeassistant/releases/tag/2026.11.3-CE-ubuntu24.04-r2)
- Image: [`docker.io/readystack/homeassistant:2026.11.3-CE-ubuntu24.04-r2`](https://hub.docker.com/r/readystack/homeassistant/tags), manifest digest `sha256:907cc6188251cfe60fa9207a34f419c1f394ab7f8f4646024157374e32395135`
- Product page: https://readystack.dev/products/homeassistant
- Source and build recipe: https://readystack.dev/products/homeassistant/recipe
- Build trail: https://readystack.dev/products/homeassistant/trail/2026.11.3-CE-ubuntu24.04-r2
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=homeassistant

## The image

Single container running Home Assistant Core in the foreground against a self-contained SQLite recorder database. This is Home Assistant CORE — not Home Assistant OS and not the Supervisor, so there are no add-ons and no supervisor-managed updates.

## Who uses Home Assistant and why

Home owners, tinkerers and DIY enthusiasts who want to automate their homes with local control and privacy.

Home Assistant is open-source home automation. It brings devices from many makers together through integrations and runs automations locally, on a small computer or server at home.

A typical use: A household has smart plugs, motion sensors and a thermostat from different makers, each with its own app. Home Assistant brings them into one dashboard and runs automations such as switching off the lights when everyone has left, on a local server, so the home's data stays in the house.

From the upstream project's own description: https://github.com/home-assistant/core, https://www.home-assistant.io/.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-12-02 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 207 packages with copyleft licences (GPL, LGPL, MPL), 203 of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`homeassistant`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-12-02; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/homeassistant.

Home Assistant is distributed under its upstream licence (Apache-2.0 AND GPL-3.0-only AND GPL-3.0-or-later AND GPL-2.0-or-later); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [2026.11.3-CE-ubuntu24.04-r2 release](https://github.com/readystack-dev/homeassistant/releases/tag/2026.11.3-CE-ubuntu24.04-r2): `ReadyStack-homeassistant-2026.11.3-CE-ubuntu24.04-r2.tar.gz` (694.3 MB), SHA-256 `343285f72dbe120e6fb821f270d35f2beaa978382a00c6389168b87ccde7d7dc`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-homeassistant-2026.11.3-CE-ubuntu24.04-r2.rebuild.json.sigstore ReadyStack-homeassistant-2026.11.3-CE-ubuntu24.04-r2.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-homeassistant-2026.11.3-CE-ubuntu24.04-r2.tar.gz
cd 2026.11.3-CE-ubuntu24.04-r2
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-homeassistant-2026.11.3-CE-ubuntu24.04-r2.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/homeassistant/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
