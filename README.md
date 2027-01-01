# Content Mycelial Network (CMN)

A sovereign-first protocol for code distribution and evolution tracking. Domains publish signed, hash-verified packages — no central registry.

Homepage: https://cmn.dev

## Install

```powershell
scoop bucket add cmnspore https://github.com/cmnspore/scoop-bucket
```

Then run one complete 64-bit Windows install command from the table.

## Manifests

| Manifest | Version | Install command | Description |
|---|---|---|---|
| [hypha](bucket/hypha.json) | 0.7.0 | `scoop install cmnspore/hypha` | The reference client for the Content Mycelial Network (CMN): find, review, and take spores, and publish your own from your own domain. |
| [synapse](bucket/synapse.json) | 0.5.0 | `scoop install cmnspore/synapse` | The reference CMN indexer — ingests signed manifests, indexes spores and myceliums, serves discovery queries, and syncs across instances via Nostr. |
