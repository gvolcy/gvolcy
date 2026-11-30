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

<div align="center">

| 🜲 **VOLCY** | 🜲 **SILEM** | ⚙️ **Hybrid-Node** |
|:---:|:---:|:---:|
| [![VOLCY](https://raw.githubusercontent.com/gvolcy/VOLCY/main/logo64x64.png)](https://github.com/gvolcy/VOLCY) | [![SILEM](https://raw.githubusercontent.com/gvolcy/SILEM/main/icon.png)](https://github.com/gvolcy/SILEM) | [![Hybrid-Node](https://img.shields.io/badge/Hybrid--Node-0E7490?style=for-the-badge&logo=kubernetes&logoColor=white)](https://github.com/gvolcy/Hybrid-Node) |
| Cardano SPO | Silem Foundation | Docker · Helm · K3s |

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

<p align="center">
  <img src="https://img.shields.io/badge/cardano--node-0B1220?style=flat-square&logo=cardano&logoColor=0033AD" alt="cardano-node"/>
  <img src="https://img.shields.io/badge/Mithril-0B1220?style=flat-square&logo=apache&logoColor=67E8F9" alt="Mithril"/>
  <img src="https://img.shields.io/badge/CNCLI-0B1220?style=flat-square&logo=gnubash&logoColor=A5F3FC" alt="CNCLI"/>
  <img src="https://img.shields.io/badge/Docker-0B1220?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker"/>
  <img src="https://img.shields.io/badge/GHCR-0B1220?style=flat-square&logo=github&logoColor=white" alt="GHCR"/>
  <img src="https://img.shields.io/badge/Helm-0B1220?style=flat-square&logo=helm&logoColor=0F1689" alt="Helm"/>
  <img src="https://img.shields.io/badge/K3s-0B1220?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="K3s"/>
  <img src="https://img.shields.io/badge/Prometheus-0B1220?style=flat-square&logo=prometheus&logoColor=E6522C" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-0B1220?style=flat-square&logo=grafana&logoColor=F46800" alt="Grafana"/>
  <img src="https://img.shields.io/badge/Discord-0B1220?style=flat-square&logo=discord&logoColor=5865F2" alt="Discord"/>
</p>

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
