<div align="center">

# Gregory Volcy
### SPO · Cardano · Apex Fusion · Midnight ops

Stake pool operator and infrastructure engineer running production Cardano pools,
Apex Fusion nodes, and Midnight stack services — Docker, Helm, and K3s fleets.

`cardano-node` · `k3s` · `helm` · `mithril` · `cncli` · `prometheus` · `bash`

<br/>

[volcyada.com](https://volcyada.com/) ·
[Twitter / X](https://x.com/gvolcy) ·
[GitHub](https://github.com/gvolcy)

<br/>

[Profile](#profile) ·
[Ops](#ops) ·
[Pools](#pools) ·
[Projects](#projects) ·
[Stack](#stack)

</div>

---

<a id="profile"></a>

## Profile

I operate and automate blockchain infrastructure end-to-end: block producers, relays,
KES/lifecycle jobs, Mithril, monitoring, and multi-network rollouts (mainnet, preprod, preview).

Focus areas:

- **Cardano SPO** — VOLCY & SILEM pools, relay mesh, pool metadata, epoch-aware ops
- **Apex Fusion** — node / relay deployments alongside the Cardano fleet
- **Midnight** — Cardano-adjacent Midnight node and tooling ops
- **Platform** — Hybrid-Node: one image + Helm/K3s model across chains

---

<a id="ops"></a>

## What I run

| Layer | Practice |
|-------|----------|
| **Fleet** | K3s on dedicated hosts — BPs isolated, relays first on upgrades |
| **Images** | GHCR-pinned Hybrid-Node builds (no ad-hoc binary overlays as fleet truth) |
| **Safety** | Observe-only watchers (pool params, key audit, relay TCP) + Discord node alerts |
| **Networks** | Cardano mainnet / preprod / preview · Apex Fusion · Midnight |

---

<a id="pools"></a>

## Pools

| Pool | Network | Role |
|------|---------|------|
| **[VOLCY](https://github.com/gvolcy/VOLCY)** | Cardano mainnet (+ testnets) | VolcyADA stake pool |
| **[SILEM](https://github.com/gvolcy/SILEM)** | Cardano mainnet (+ testnets) | Silem Foundation stake pool |

Metadata & logos live in the pool repos (jsDelivr / raw GitHub for on-chain URLs).

---

<a id="projects"></a>

## Selected projects

| Project | What it is |
|---------|------------|
| **[Hybrid-Node](https://github.com/gvolcy/Hybrid-Node)** | Multi-chain node framework — Cardano & Apex Fusion via Docker, Helm, K3s |
| **[SILEM](https://github.com/gvolcy/SILEM)** | Official SILEM pool metadata |
| **[VOLCY](https://github.com/gvolcy/VOLCY)** | VOLCY pool metadata / branding |
| **[silem-pool-metadata](https://github.com/gvolcy/silem-pool-metadata)** | SILEM metadata package |
| **[volcy-pool-metadata](https://github.com/gvolcy/volcy-pool-metadata)** | VOLCY metadata package |

---

<a id="stack"></a>

## Stack

**Chains:** Cardano · Apex Fusion · Midnight  
**Node ops:** cardano-node · cardano-cli · Mithril · CNCLI · Guild CNTools / gLiveView  
**Platform:** Docker · GHCR · Helm · K3s · bash / systemd-adjacent job patterns  
**Observability:** Prometheus · Grafana · Discord webhooks · CronJob health probes  

---

<div align="center">

**Looking for:** SPO collaboration, Cardano infra reviews, Apex Fusion / Midnight ops partners.

<br/>

<sub>Montréal · VolcyADA / SILEM Foundation</sub>

</div>
