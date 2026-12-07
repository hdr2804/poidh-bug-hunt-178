# poidh Bug Hunt — Verified Findings

Full report: **[REPORT.md](REPORT.md)** · Raw API responses: [`evidence/`](evidence/)

4 bugs verified live on 2026-12-07 against the poidh website, MCP, and indexer:

1. **An invisible claim** — Arbitrum #305's only claim (id 991) exists in the indexer but the website and MCP report 0 claims / `hasClaims: false`. The claim is ~9,300 claim-IDs old, so it is not indexing lag.
2. **22 bounty-ID collisions** — poidh v2 and v3 share `(chainId, onChainId)` values, and neither API exposes a contract/version field to tell the bounties apart.
3. **Deadlines are always `null`** — even when a bounty's description states an exact deadline, the `deadline` field is null in the MCP, the indexer, and the website's data endpoint.
4. **Claimant field-name inconsistency** — `issuer` on bounty objects and indexer claims, but MCP claim objects have no `issuer` key at all (the address is `issuerAddress`).

Submitted as a claim on [poidh Arbitrum bounty #178](https://poidh.xyz/arbitrum/bounty/178) ("poidh bug hunt 🐛").
