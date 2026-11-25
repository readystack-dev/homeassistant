# Home Assistant: ReadyStack build kit

The offline build kit for the Docker image `readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [2026.11.2-CE-ubuntu24.04-r3](https://github.com/readystack-dev/homeassistant/releases/tag/2026.11.2-CE-ubuntu24.04-r3)
- Image: [`docker.io/readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3`](https://hub.docker.com/r/readystack/homeassistant/tags), manifest digest `sha256:c4bb2f2b3722097e6a6123b7a658f29bc631353e5957226004b0d28e1653bf8e`
- Product page: https://readystack.dev/products/homeassistant
- Source and build recipe: https://readystack.dev/products/homeassistant/recipe
- Build trail: https://readystack.dev/products/homeassistant/trail/2026.11.2-CE-ubuntu24.04-r3
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=homeassistant

## The image

Single container running Home Assistant Core in the foreground against a self-contained SQLite recorder database. This is Home Assistant CORE — not Home Assistant OS and not the Supervisor, so there are no add-ons and no supervisor-managed updates.

## Who uses Home Assistant and why

Home owners, tinkerers and DIY enthusiasts who want to automate their homes with local control and privacy.

Home Assistant is open-source home automation. It brings devices from many makers together through integrations and runs automations locally, on a small computer or server at home.

A typical use: A household has smart plugs, motion sensors and a thermostat from different makers, each with its own app. Home Assistant brings them into one dashboard and runs automations such as switching off the lights when everyone has left, on a local server, so the home's data stays in the house.

From the upstream project's own description: https://github.com/home-assistant/core, https://www.home-assistant.io/.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-11-24 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 207 packages with copyleft licences (GPL, LGPL, MPL), 203 of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`homeassistant`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-11-24; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/homeassistant.

Home Assistant is distributed under its upstream licence (Apache-2.0 AND GPL-3.0-only AND GPL-3.0-or-later AND GPL-2.0-or-later); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [2026.11.2-CE-ubuntu24.04-r3 release](https://github.com/readystack-dev/homeassistant/releases/tag/2026.11.2-CE-ubuntu24.04-r3): `ReadyStack-homeassistant-2026.11.2-CE-ubuntu24.04-r3.tar.gz` (698.5 MB), SHA-256 `d86bf74d1094292cd00461effa6fb0343607d683c3ee879dec167778ce68d0f0`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-homeassistant-2026.11.2-CE-ubuntu24.04-r3.rebuild.json.sigstore ReadyStack-homeassistant-2026.11.2-CE-ubuntu24.04-r3.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-homeassistant-2026.11.2-CE-ubuntu24.04-r3.tar.gz
cd 2026.11.2-CE-ubuntu24.04-r3
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-homeassistant-2026.11.2-CE-ubuntu24.04-r3.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/homeassistant/recipe. The complete kit is the release download. Each release is a tag here.

— ReadyStack · https://readystack.dev
