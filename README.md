<!--
  Profile README — gvolcy
  Visual: slate + cyan (Cardano-adjacent). No full name.
-->

<div align="center">
  <img src="./Media/banner.svg" alt="gvolcy multi-chain stake pool ops" width="100%"/>
</div>

<br/>

<div align="center">

[![Website](https://img.shields.io/badge/volcyada.com-0B1220?style=for-the-badge&logo=google-chrome&logoColor=67E8F9)](https://volcyada.com/)
[![X](https://img.shields.io/badge/gvolcy-0B1220?style=for-the-badge&logo=x&logoColor=67E8F9)](https://x.com/gvolcy)
[![GitHub](https://img.shields.io/badge/gvolcy-0B1220?style=for-the-badge&logo=github&logoColor=67E8F9)](https://github.com/gvolcy)
[![Profile views](https://komarev.com/ghpvc/?username=gvolcy&color=0e7490&style=for-the-badge)](https://github.com/gvolcy)

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=67E8F9&center=true&vCenter=true&width=720&height=45&lines=SPO+%C2%B7+Cardano+mainnet+BPs+%26+relays;Apex+Fusion+%C2%B7+Midnight+ops;Leios+%C2%B7+Dijkstra+fleet+experience;Hybrid-Node+%C2%B7+K3s+%C2%B7+GHCR+pins" alt="typing headline"/>

<img src="./Media/divider.svg" width="320" alt=""/>

</div>

### `>_` whoami

Production **stake-pool + multi-chain node ops**. I keep BPs quiet around leader slots, upgrade **relays first**, pin images from **GHCR**, and ship observe-only Discord alerts for pool params, key hygiene, and relay reachability.

### 📡 currently running

```text
 image   ghcr.io/gvolcy/hybrid-node:cardano-11.1.3
 BPs     cardano-volcy · cardano-silem          (mainnet)
 relays  relaynode1.volcyada.com:3002
         relaynode2.volcyada.com:3003
         relaynode3.volcyada.com:3007
 also    Apex Fusion · Midnight · Leios · Dijkstra · preprod/preview
 watch   pool-params · key-audit · relay TCP → Discord node-alert
```

<img src="./Media/divider.svg" width="320" alt=""/>

### 🜲 pools

<div align="center">

| | **VOLCY** | **SILEM** |
|:---:|:---:|:---:|
| | <a href="https://github.com/gvolcy/VOLCY"><img src="https://raw.githubusercontent.com/gvolcy/volcy-pool-metadata/main/logo.png" alt="VOLCY" width="128" height="128"/></a> | <a href="https://github.com/gvolcy/SILEM"><img src="https://raw.githubusercontent.com/gvolcy/SILEM/main/icon.png" alt="SILEM" width="64" height="64"/></a> |
| | VolcyADA SPO | Silem Foundation |
| explorers | [![cexplorer](https://img.shields.io/badge/Cexplorer-0033AD?style=flat-square)](https://cexplorer.io/pool/pool1u0u2s080a5plun4acn6s70xa3q98ct7skt88l7w6nnwwyl9ecym) [![adapools](https://img.shields.io/badge/AdaPools-0E7490?style=flat-square)](https://adapools.org/pool/e3f8a83cefed03fe4ebdc4f50f3cdd880a7c2fd0b2ce7ff9da9cdce2) [![pooltool](https://img.shields.io/badge/PoolTool-102A43?style=flat-square)](https://pooltool.io/pool/e3f8a83cefed03fe4ebdc4f50f3cdd880a7c2fd0b2ce7ff9da9cdce2/epochs) | [![cexplorer](https://img.shields.io/badge/Cexplorer-0033AD?style=flat-square)](https://cexplorer.io/pool/pool1yze2j2m286u2evnsphkaz3uyx805wxrg9qqn9ftns43kypl45kq) [![adapools](https://img.shields.io/badge/AdaPools-0E7490?style=flat-square)](https://adapools.org/pool/20b2a92b6a3eb8acb2700dedd1478431df471868280132a573856362) [![pooltool](https://img.shields.io/badge/PoolTool-102A43?style=flat-square)](https://pooltool.io/pool/20b2a92b6a3eb8acb2700dedd1478431df471868280132a573856362/epochs) |
| meta | [github.com/gvolcy/VOLCY](https://github.com/gvolcy/VOLCY) | [github.com/gvolcy/SILEM](https://github.com/gvolcy/SILEM) |

</div>

<img src="./Media/divider.svg" width="320" alt=""/>

### 🌐 networks

<p align="center">
  <img src="https://img.shields.io/badge/Cardano-0033AD?style=for-the-badge&logo=cardano&logoColor=white" alt="Cardano"/>
  <img src="https://img.shields.io/badge/Apex%20Fusion-102A43?style=for-the-badge&logo=linktree&logoColor=67E8F9" alt="Apex Fusion"/>
  <img src="https://img.shields.io/badge/Midnight-0B1220?style=for-the-badge&logo=moon&logoColor=A5F3FC" alt="Midnight"/>
  <img src="https://img.shields.io/badge/Leios-0E7490?style=for-the-badge&logo=lightning&logoColor=white" alt="Leios"/>
  <img src="https://img.shields.io/badge/Dijkstra-155E75?style=for-the-badge&logo=graphql&logoColor=white" alt="Dijkstra"/>
</p>

| Network | What I actually run |
|--------:|:--------------------|
| **Cardano** | Mainnet BPs + 3-relay mesh · preprod/preview · Mithril · CNCLI · Guild tooling |
| **Apex Fusion** | Mainnet/testnet relays & nodes on the same Hybrid-Node / K3s model |
| **Midnight** | Node + companion services in the fleet |
| **Leios** | Hybrid-Node chain pack · vote-state helpers · gLiveView operator UX |
| **Dijkstra** | Dijkstra relays on the multi-host K3s mesh with Cardano relays |

<img src="./Media/divider.svg" width="320" alt=""/>

### 🛰️ fleet doctrine

```text
┌─────────────────────────────────────────────────────────────┐
│  RELAYS FIRST  →  pin GHCR  →  observe-only alerts          │
│  no BP restarts near slots  ·  TraceOptions stay on         │
│  pool-params · key-audit · relay TCP → Discord node-alert   │
└─────────────────────────────────────────────────────────────┘
```

| Layer | Practice |
|------:|:---------|
| **Hosts** | Dedicated K3s — BPs isolated from public relays |
| **Images** | `ghcr.io/...` tags only (no local binary overlay as fleet truth) |
| **Watchers** | Hourly pool-params · daily key audit · 5‑min relay TCP |
| **Alerting** | One Discord **node-alert** channel across nets |

<img src="./Media/divider.svg" width="320" alt=""/>

### 🚀 featured work

<div align="center">
  <a href="https://github.com/gvolcy/Hybrid-Node">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=gvolcy&repo=Hybrid-Node&theme=radical&hide_border=true&bg_color=0B1220&title_color=67E8F9&icon_color=22D3EE&text_color=CBD5E1" alt="Hybrid-Node"/>
  </a>
  <a href="https://github.com/gvolcy/SILEM">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=gvolcy&repo=SILEM&theme=radical&hide_border=true&bg_color=0B1220&title_color=67E8F9&icon_color=22D3EE&text_color=CBD5E1" alt="SILEM"/>
  </a>
  <a href="https://github.com/gvolcy/VOLCY">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=gvolcy&repo=VOLCY&theme=radical&hide_border=true&bg_color=0B1220&title_color=67E8F9&icon_color=22D3EE&text_color=CBD5E1" alt="VOLCY"/>
  </a>
</div>

<img src="./Media/divider.svg" width="320" alt=""/>

### 🧰 stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=linux,bash,docker,kubernetes,prometheus,grafana,githubactions,git&theme=dark" alt="ops stack"/>
  <br/><br/>
  <img src="https://img.shields.io/badge/cardano--node_11.1.3-0033AD?style=for-the-badge&logo=cardano&logoColor=white" alt="cardano-node"/>
  <img src="https://img.shields.io/badge/Mithril_2642.0-0E7490?style=for-the-badge" alt="Mithril"/>
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm"/>
  <img src="https://img.shields.io/badge/K3s-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="K3s"/>
  <img src="https://img.shields.io/badge/GHCR-0B1220?style=for-the-badge&logo=github&logoColor=white" alt="GHCR"/>
  <img src="https://img.shields.io/badge/Discord_alerts-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/>
</div>

<img src="./Media/divider.svg" width="320" alt=""/>

### 🗓️ public ops cadence

Real commits only (no empty noise) — keeps the rank climbing the honest way:

| Cadence | Where | Examples |
|--------:|:------|:---------|
| **Weekly** | [Hybrid-Node](https://github.com/gvolcy/Hybrid-Node) | watchers, entrypoint hardening, chain packs, docs |
| **As needed** | [VOLCY](https://github.com/gvolcy/VOLCY) / [SILEM](https://github.com/gvolcy/SILEM) / metadata repos | logos, CIP-6 JSON, explorer links |
| **Profile** | [gvolcy/gvolcy](https://github.com/gvolcy/gvolcy) | fleet pin strip, badges, running image tag |

<img src="./Media/divider.svg" width="320" alt=""/>

### 📊 github pulse

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=gvolcy&show_icons=true&theme=radical&hide_border=true&bg_color=0B1220&title_color=67E8F9&icon_color=22D3EE&text_color=CBD5E1&ring_color=0E7490" alt="stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=gvolcy&layout=compact&theme=radical&hide_border=true&bg_color=0B1220&title_color=67E8F9&text_color=CBD5E1" alt="langs"/>
  <br/>
  <img src="https://streak-stats.demolab.com?user=gvolcy&theme=radical&hide_border=true&background=0B1220&ring=0E7490&fire=22D3EE&currStreakLabel=67E8F9" alt="streak"/>
  <br/>
  <img width="90%" src="https://github-readme-activity-graph.vercel.app/graph?username=gvolcy&theme=react-dark&bg_color=0B1220&color=67E8F9&line=22D3EE&point=A5F3FC&area=true&hide_border=true" alt="activity"/>
</div>

<br/>

<div align="center">

**open to** SPO collab · Cardano infra reviews · Apex Fusion / Midnight / Leios / Dijkstra ops partners

<sub>Montréal · VolcyADA / SILEM Foundation</sub>

</div>
