<div align="center">

<img src="https://github.com/DineroLabs.png?size=180" width="120" alt="Dinero" />

# Dinero

**Real Money For Free People**

Self-custody by default. Fair launch. No premine.

[![Current source](https://img.shields.io/badge/source-dinero--v8-blue)](https://github.com/DineroLabs/dinero-v8)
[![Downloads](https://img.shields.io/badge/downloads-v8%20releases-blue)](https://github.com/DineroLabs/dinero-v8/releases)
[![Website](https://img.shields.io/badge/website-dinerolabs.org-0066CC)](https://dinerolabs.org)

</div>

---

## Current Project

Dinero v8 is the canonical release lane for the daemon, CLI, Qt desktop wallet,
NodeCore mobile runtime, bridge/proof serving, and mining components.

- Source: [DineroLabs/dinero-v8](https://github.com/DineroLabs/dinero-v8)
- Downloads: [dinero-v8 releases](https://github.com/DineroLabs/dinero-v8/releases)
- Website: [dinerolabs.org](https://dinerolabs.org)
- Explorer: [explorer.dinero-coin.com](https://explorer.dinero-coin.com/)

Older v2 release repositories are retired archives. New installs and fleet
deployments should use the v8 release lane.

## Repositories

| Repo | What it is |
|---|---|
| [dinero-v8](https://github.com/DineroLabs/dinero-v8) | Canonical v8 monorepo: daemon, CLI, Qt, NodeCore, mining, packaging, and releases |
| [dinero-sv2](https://github.com/DineroLabs/dinero-sv2) | Stratum V2 pool, Template Provider, CPU miner, and GPU miner backends |
| [DineroDPI](https://github.com/DineroLabs/DineroDPI) | iOS self-custody wallet; App Store builds exclude mining |
| [dinero-explorer](https://github.com/DineroLabs/dinero-explorer) | Public block explorer |
| [dinerolabs.org](https://github.com/DineroLabs/dinerolabs.org) | Canonical website and installer landing page |
| [dinero-stratum](https://github.com/DineroLabs/dinero-stratum) | Legacy Stratum V1 server, maintained separately from the v8/SV2 mining lane |

## Network

- Mainnet RPC: `20998`
- Mainnet P2P: `20999`
- Reference SV2 pool: `173.249.200.59:4444`
- Reference SV2 Noise key: `bcaa90dba639e2d57baa4c6de8c88647a82f02669cb0395f0d9a44c0e4ec2931`

## Verifying Downloads

Release assets are published from [DineroLabs/dinero-v8 releases](https://github.com/DineroLabs/dinero-v8/releases).
Use the `SHA256SUMS` file shipped with each release candidate, and on macOS
verify the signed/notarized application bundle:

```bash
spctl -a -t exec -vv Dinero-Qt.app
```

---

<div align="center">
<sub>Dinero Labs · <a href="https://dinerolabs.org">dinerolabs.org</a></sub>
</div>
