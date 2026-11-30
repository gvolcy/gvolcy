<div align="center">

# gvolcy
### SPO · Cardano · Apex Fusion · Midnight · Leios · Dijkstra ops

Stake pool operator and infrastructure engineer running production Cardano pools,
Apex Fusion nodes, Midnight stack services, plus Leios and Dijkstra network ops —
Docker, Helm, and K3s fleets.

`cardano-node` · `leios` · `dijkstra` · `k3s` · `helm` · `mithril` · `cncli` · `prometheus`

<br/>

[volcyada.com](https://volcyada.com/) ·
[Twitter / X](https://x.com/gvolcy) ·
[GitHub](https://github.com/gvolcy)

<br/>

[Profile](#profile) ·
[Ops](#ops) ·
[Networks](#networks) ·
[Pools](#pools) ·
[Projects](#projects) ·
[Stack](#stack)

</div>

---

<a id="profile"></a>

## Profile

I operate and automate blockchain infrastructure end-to-end: block producers, relays,
KES/lifecycle jobs, Mithril, monitoring, and multi-network rollouts.

Focus areas:

- **Cardano SPO** — VOLCY & SILEM pools, relay mesh, pool metadata, epoch-aware ops
- **Apex Fusion** — node / relay deployments alongside the Cardano fleet
- **Midnight** — Cardano-adjacent Midnight node and tooling ops
- **Leios** — Hybrid-Node Leios chain bring-up, vote-state tooling, gLiveView patches
- **Dijkstra** — Dijkstra relay / node ops in the same K3s fleet model
- **Platform** — Hybrid-Node: one image + Helm/K3s model across chains

---

<a id="ops"></a>

## What I run

| Layer | Practice |
|-------|----------|
| **Fleet** | K3s on dedicated hosts — BPs isolated, relays first on upgrades |
| **Images** | GHCR-pinned Hybrid-Node builds (no ad-hoc binary overlays as fleet truth) |
| **Safety** | Observe-only watchers (pool params, key audit, relay TCP) + Discord node alerts |
| **Networks** | Cardano mainnet / preprod / preview · Apex Fusion · Midnight · Leios · Dijkstra |

---

<a id="networks"></a>

## Network experience

| Network | Experience |
|---------|------------|
| **Cardano** | Production SPO (mainnet BPs + relays), preprod/preview, Mithril, CNCLI, Guild tooling |
| **Apex Fusion** | Mainnet / testnet relay and node deployments via Hybrid-Node Helm/K3s |
| **Midnight** | Node + companion services (db-sync / Ogmios-style stack) in fleet |
| **Leios** | Chain packaging in Hybrid-Node, Leios vote-state helpers, operator UX (gLiveView panel) |
| **Dijkstra** | Dijkstra relays co-located on the multi-host K3s mesh with Cardano relays |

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
| **[Hybrid-Node](https://github.com/gvolcy/Hybrid-Node)** | Multi-chain node framework — Cardano, Apex Fusion, Leios, Dijkstra, Midnight-ready — Docker, Helm, K3s |
| **[SILEM](https://github.com/gvolcy/SILEM)** | Official SILEM pool metadata |
| **[VOLCY](https://github.com/gvolcy/VOLCY)** | VOLCY pool metadata / branding |
| **[silem-pool-metadata](https://github.com/gvolcy/silem-pool-metadata)** | SILEM metadata package |
| **[volcy-pool-metadata](https://github.com/gvolcy/volcy-pool-metadata)** | VOLCY metadata package |

---

<a id="stack"></a>

## Stack

**Chains:** Cardano · Apex Fusion · Midnight · Leios · Dijkstra  
**Node ops:** cardano-node · cardano-cli · Mithril · CNCLI · Guild CNTools / gLiveView  
**Platform:** Docker · GHCR · Helm · K3s · bash  
**Observability:** Prometheus · Grafana · Discord webhooks · CronJob health probes  

---

<div align="center">

**Looking for:** SPO collaboration, Cardano infra reviews, Apex Fusion / Midnight / Leios / Dijkstra ops partners.

<br/>

<sub>Montréal · VolcyADA / SILEM Foundation</sub>

</div>
