# Praxis Recon Daily Literature Scan

Generated: 2026-12-08 00:06 UTC
Lookback window: 2 day(s)
Minimum score: 2
New flagged works: 1

## Flagged Works

| Rank | Score | Topic | Published | Title | Venue | Link |
| --- | ---: | --- | --- | --- | --- | --- |
| 1 | 6 | Provenance-aware tool-boundary monitoring | 2026-12-06 | Layered blockchain and lightweight PBFT for secure V2X communication in cloud road vehicle integrated intelligent connected vehicles | Discover Computing | [source](https://doi.org/10.1007/s10791-026-10940-1) |

## Triage Notes

### 1. Layered blockchain and lightweight PBFT for secure V2X communication in cloud road vehicle integrated intelligent connected vehicles

- Topic: Provenance-aware tool-boundary monitoring
- Authors: Wenni Xiao, Liqiong Pan, Ruting Li, Mingyu Lu
- Published: 2026-12-06
- Venue/type: Discover Computing / article
- DOI: https://doi.org/10.1007/s10791-026-10940-1
- URL: https://doi.org/10.1007/s10791-026-10940-1
- Opportunity score: 6
- Matched tags: future work, security
- Why flagged: Matches Praxis topic terms and opportunity language.

Abstract excerpt:

> In cloud-road-vehicle integrated V2X (Vehicle-to-Everything) communication, centralized identity management is vulnerable to single-point-of-failure attacks, and the lack of trusted sharing of multi-source data leads to communication security risks. To address these issues, this paper proposes a layered blockchain architecture based on lightweight PBFT (Practical Byzantine Fault Tolerance) consensus and smart contracts. A layered blockchain network is constructed, with vehicles acting as light nodes initiating transactions. Roadside Units (RSUs) form the consortium blockchain consensus layer, while the cloud-based main chain is responsible for global coordination. Smart contracts implement decentralized identity registration and roaming authentication, reducing dependence on centralized Certificate Authorities (CAs). The lightweight PBFT consensus is optimized through dynamic admission, aggregate signatures, and adaptive view switching to reduce communication overhead and latency in highly dynamic environments. V2X payloads are encrypted and retained in off-chain distributed storage, while their hashes, transaction metadata, access-control decisions, and audit records are anchored on-chain to support traceability. Experiments in a co-simulation environment (NS-3/SUMO/Veins coupled with a Hyperledger Fabric 2.5 deployment, up to 200 vehicles and 13 RSU consensus nodes) show that

Praxis next step: review the paper, inspect future-work/limitations sections, and decide whether it should become a new PX candidate or update an existing experiment lane.

