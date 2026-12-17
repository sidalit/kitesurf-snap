<div align="center">

<img src="snap/gui/kitesurf.png" alt="Kitesurf logo" width="128" />

# Kitesurf

**Browse the web in your terminal**

[![kitesurf](https://snapcraft.io/kitesurf/badge.svg)](https://snapcraft.io/kitesurf)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Kitesurf](https://github.com/cloudflare/kitesurf), Cloudflare’s terminal client for its experimental browser engine.

</div>

---

## Getting Started

<a href="https://snapcraft.io/kitesurf"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install kitesurf --edge
```

## Configure

Try the public playground with `kitesurf --playground https://example.com/`.
For Cloudflare Browser Run, connect your desktop keyring and sign in:

```bash
sudo snap connect kitesurf:password-manager-service
kitesurf login
```

In terminals without a desktop keyring, set `CLOUDFLARE_ACCOUNT_ID` and
`KITESURF_API_TOKEN` as described in the [upstream guide](https://github.com/cloudflare/kitesurf/tree/main/packages/kitesurf-cli#run).

## Limitations

- The CLI connects to Browser Run, the public playground, or an existing
  Kitesurf engine. It does not include the engine itself.
- The upstream repository has engine tags but no CLI tags. The edge channel
  follows CLI development snapshots.

## Build

```bash
git clone https://github.com/sidalit/kitesurf-snap.git
cd kitesurf-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/kitesurf-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/cloudflare/kitesurf/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/kitesurf-snap/blob/main/LICENSE).
