# Home Assistant: ReadyStack build kit

The offline build kit for the Docker image `readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [2026.11.2-CE-ubuntu24.04-r3](https://github.com/readystack-dev/homeassistant/releases/tag/2026.11.2-CE-ubuntu24.04-r3)
- Image: [`docker.io/readystack/homeassistant:2026.11.2-CE-ubuntu24.04-r3`](https://hub.docker.com/r/readystack/homeassistant/tags), manifest digest `sha256:c4bb2f2b3722097e6a6123b7a658f29bc631353e5957226004b0d28e1653bf8e`
- Product page: https://readystack.dev/products/homeassistant
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=homeassistant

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
