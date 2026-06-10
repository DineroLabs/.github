<div align="center">

<img src="https://github.com/DineroLabs.png?size=180" width="120" alt="Dinero" />

# Dinero

**Real Money For Free People**

Self-custody by default. Fair launch. No premine.

[![Current source](https://img.shields.io/badge/source-dinero--v8-blue)](https://github.com/DineroLabs/dinero-v8)
[![Downloads](https://img.shields.io/badge/downloads-v8%20releases-blue)](https://github.com/DineroLabs/dinero-v8/releases)
[![Website](https://img.shields.io/badge/website-dinerolabs.org-0066CC)](https://dinerolabs.org)
[![Discussions](https://img.shields.io/badge/community-discussions-6f42c1)](https://github.com/DineroLabs/dinero-v8/discussions)

</div>

---

## Start Here

| I want to... | Go here |
|---|---|
| Download the current wallet or daemon | [dinero-v8 releases](https://github.com/DineroLabs/dinero-v8/releases) |
| Read the source | [DineroLabs/dinero-v8](https://github.com/DineroLabs/dinero-v8) |
| Ask setup or operator questions | [dinero-v8 Discussions](https://github.com/DineroLabs/dinero-v8/discussions) |
| Read practical docs | [dinero-v8 Wiki](https://github.com/DineroLabs/dinero-v8/wiki) |
| Visit the website | [dinerolabs.org](https://dinerolabs.org) |
| Check the chain | [explorer.realmoneyforfreepeople.org](https://explorer.realmoneyforfreepeople.org/) |

## Current Public Projects

| Repo | What it is |
|---|---|
| [dinero-v8](https://github.com/DineroLabs/dinero-v8) | Canonical v8 monorepo: daemon, CLI, Qt desktop wallet, NodeCore, mining, packaging, tests, releases |
| [dinero-sv2](https://github.com/DineroLabs/dinero-sv2) | Stratum V2 pool, Template Provider, CPU miner, and native Metal/OpenCL/CUDA GPU miners |
| [dinero-explorer](https://github.com/DineroLabs/dinero-explorer) | Public Dinero blockchain explorer |
| [dinerolabs.org](https://github.com/DineroLabs/dinerolabs.org) | Canonical website, downloads, installer, and security pages |

## Current Network Notes

- Mainnet RPC: `20998`
- Mainnet P2P: `20999`
- Current SV2 pool: `173.249.200.59:4444`
- Current SV2 Noise key: `bcaa90dba639e2d57baa4c6de8c88647a82f02669cb0395f0d9a44c0e4ec2931`

## Releases and Verification

Release assets are published from [DineroLabs/dinero-v8 releases](https://github.com/DineroLabs/dinero-v8/releases).
Use the `SHA256SUMS` file shipped with each release candidate, and on macOS
verify the signed/notarized application bundle:

```bash
spctl -a -t exec -vv Dinero-Qt.app
```

## Legacy and Retired Repositories

Older v2-era repositories and placeholder repositories are retained only for
historical provenance. New installs, operator deployments, and support questions
should use the v8 release lane.

- Current source: [DineroLabs/dinero-v8](https://github.com/DineroLabs/dinero-v8)
- Current downloads: [dinero-v8 releases](https://github.com/DineroLabs/dinero-v8/releases)

---

<div align="center">
<sub>Dinero Labs · <a href="https://dinerolabs.org">dinerolabs.org</a></sub>
</div>
