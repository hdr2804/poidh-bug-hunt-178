# poidh Bug Hunt — Verified Findings

**Reporter:** hdr (claim on poidh Arbitrum bounty #178, "poidh bug hunt 🐛")
**Date of testing:** 2026-12-07, 16:57–16:59 UTC
**Surfaces tested:** poidh website (poidh.xyz, incl. its `/bounties/data` endpoint and page SSR payloads), the poidh MCP (`https://poidh.xyz/api/mcp`), and the poidh indexer API (`https://indexer.poidh.xyz/api/v1`)
**Method:** read-only API calls with `curl` at a polite rate. Every finding below was reproduced live during the session; raw responses are in [`evidence/`](evidence/).

**Summary: 4 verified findings** — 1 claim that is invisible everywhere except the indexer, 22 bounty-ID collisions between poidh v2 and v3, deadlines that are `null` in every API even when the bounty text states one, and a field-naming inconsistency that breaks API consumers. Section 5 lists things we checked that turned out **not** to be bugs.

---

## Finding 1 — A real claim is invisible on the website and in the MCP (only the indexer can see it)

**Severity: High.** A claimant's entry does not exist as far as the website, the MCP, and therefore the bounty issuer are concerned.

**Bounty:** Arbitrum #305, "#busch4busch" — a *"first legit claim wins"* race bounty, open since 2026-05-21 (`createdAt` 1779408502).

**Reproduction (2026-12-07):**

1. MCP, 16:57:10 UTC — `tools/call get_bounty {chain:"arbitrum", id:305}`:
   - `claims: []`, `hasClaims: false`, `hasParticipants: false`
   - Raw response: [`evidence/mcp_arb305.json`](evidence/mcp_arb305.json)
2. Indexer, 16:57:12 UTC — `GET /api/v1/claims?bountyId=305&chainId=42161`:
   - **1 claim**: id **991**, title **"busch beer"**, issuer `0xf3542fbf2063fe397932ad3d35f3ae7ee9a4e7e1`, `onChainId` 557, `isAccepted` false
   - Raw response: [`evidence/idx_arb305_claims.json`](evidence/idx_arb305_claims.json)
3. Website, same session — the server-rendered payload of `https://poidh.xyz/arbitrum/bounty/305` contains `hasClaims: false`, and the claim's title appears nowhere in the page.

**Why this is not just indexing lag:** poidh claim IDs are global and sequential. At fetch time the newest claim on the platform was id **10346** — claim 991 predates roughly **9,300** later claims, and the bounty itself has been open for ~6.5 months. A claim that old should have synced long ago. (For contrast: a claim submitted *minutes* before our test on Base #1583 was missing from the MCP but present in the indexer — that one *is* normal lag, and we do not count it as a bug; see §5.)

**Scope check (same session):** the discrepancy is isolated, not a chain-wide outage — Arbitrum #176 agrees across both APIs (12 claims each), Arbitrum #337 agrees (0 each), and Base #999 / #1037 agree (2 and 1).

**Impact:** bounty #305 is a first-come race. Its only entry is invisible to the issuer through every first-party surface, so the race can be judged as having no entries and the claimant can never win. The same failure mode on any other bounty silently erases a user's work.

**Suggested fix:** reconcile the MCP/website claim store against the indexer for bounty 305 (Arbitrum) and add a cross-source consistency check (claim count per bounty, MCP vs indexer) to monitoring — the two systems should never disagree for months without an alert.

---

## Finding 2 — `(chainId, onChainId)` does not uniquely identify a bounty: 22 v2/v3 collisions, and no API field says which contract a bounty belongs to

**Severity: High for API consumers / integrators.**

The indexer merges poidh v2 and v3 bounties into one global ID sequence. In the in-progress bounty list fetched 2026-12-07 (337 records):

- **107 of 337** records have `id ≠ onChainId`.
- **22 duplicate `(chainId, onChainId)` pairs** exist — the same on-chain bounty number on the same chain refers to **two different live bounties** (one v2, one v3). Examples on Base:
  - `onChainId` 13 → indexer id **13** "Take a pic of a parking lot" **and** indexer id **999** "Ramus Grove Stewardship"
  - `onChainId` 51 → id **51** "THUMBS UP" and id **1037** "test"
  - `onChainId` 206 → id **206** "Best way to play Wind Waker" and id **1192** "Help Fund A Theoretical Neuroscience Pap…"
  - `onChainId` 237 → id **237** "Who am I?" and id **1223** "Share $Space on X with screenshot — $5"
  - `onChainId` 245 → id **245** "rosh test bounty" and id **1231** "Test bounty"

Neither API exposes the field that would disambiguate this: the indexer bounty object has keys `amount, chainId, createdAt, deadline, description, id, inProgress, isCanceled, isJoinedBounty, isMultiplayer, isVoting, issuer, onChainId, title` — **no contract address, no version**. The MCP bounty object likewise has no contract/version field.

**Impact:** any integration, spreadsheet, bot, or analytics tool that keys bounties by `(chain, onChainId)` — the natural on-chain identifier — silently conflates two different bounties, attributing claims, amounts, and winners to the wrong one. The website URL uses the global indexer id (`/base/bounty/999`), while on-chain references use `onChainId` (13), and there is no published mapping between the two namespaces.

**Suggested fix:** add `contractAddress` (or `version: "v2" | "v3"`) to bounty objects in both APIs, and document that `id` is an internal sequence distinct from `onChainId`.

---

## Finding 3 — Deadlines are never machine-readable: `deadline` is `null` in the MCP, the indexer, and the website's own data — even when the bounty states an exact deadline

**Severity: Medium.** Every deadline on poidh exists only as prose inside the description.

**Reproduction (2026-12-07, 16:57–16:59 UTC), Base bounty #1583:**

- Description contains: `**Submission deadline:** Friday, December 11th at 11:59pm PST.`
- MCP `get_bounty {chain:"base", id:1583}` → `deadline: null` ([`evidence/mcp_base1583.json`](evidence/mcp_base1583.json))
- Indexer bounty record → `deadline: null`
- Website data endpoint `https://poidh.xyz/bounties/data` → `deadline: null`
- Website page SSR for `/base/bounty/1583` → `deadline: null`

Spot checks agree: indexer records for mainnet bounties 28, 40, 47 and Arbitrum 305 all return `deadline: null`.

**Impact:** no countdown timers, no "closing soon" sort or filter, no calendar exports, no reminder bots — and every user must parse prose like "Friday, December 11th at 11:59pm PST" and do their own timezone conversion to know when a bounty closes. (This bug-hunt bounty itself is an example: its window exists only as the phrase "for the next 72 hours".)

**Suggested fix:** populate the existing `deadline` field at bounty creation (a date/time picker in the create flow, stored as a timestamp), and backfill from description text where a clear date is stated.

---

## Finding 4 — The claimant's address lives under a different field name in every poidh API surface

**Severity: Low–Medium (developer experience / integration bugs).**

Verified key lists, 2026-12-07:

- **MCP bounty object:** the issuer's address is `issuer` (e.g. Base #1583 → `0x10fc964ef70c8467cd8c53e9ed9347422adf96a8`).
- **MCP claim object:** there is **no `issuer` key at all**. Keys are `claimId, description, farcasterHandle, isAccepted, issuerAddress, issuerName, profileDataUrl, profileUrl, title, twitterHandle, uri` — the address is `issuerAddress`.
- **Indexer claim object:** the same address is `issuer` (keys: `bountyId, chainId, description, id, isAccepted, isVoting, issuer, onChainId, owner, title, url`).
- **Indexer bounty object:** `issuer`.

The same split applies to IDs: MCP uses `claimId`, the indexer uses `id`.

**Impact:** a consumer who reads `claim.issuer` — the name used by three of the four object shapes — gets `null`/`undefined` for **every** MCP claim and silently produces leaderboards, notifications, and payout lists with no claimants. We hit exactly this during our own testing before catching it.

**Suggested fix:** add `issuer` as an alias on MCP claim objects (or document the divergence prominently in the MCP tool schema), and converge field names across the MCP and indexer in the next API revision.

---

## 5. Checked and NOT bugs (for the record)

- **Fresh-claim lag is normal:** Base #1583 claim 10346, submitted minutes before testing, was present in the indexer but not yet in the MCP (12 vs 13 claims at 16:57 UTC). Expected indexing delay — *not* counted above. Finding 1 is different: that claim is ~9,300 IDs old.
- **Indexer pagination is correct:** on Base #1531 (90 claims), `limit=100` returns 90 and `limit=50&offset=50` returns the remaining 40, with no overlap. `limit=200` and `limit=0` return a clean HTTP 400 `{"error":"limit must be between 1 and 100"}`; an offset past the end returns HTTP 200 with an empty list.
- **MCP error shape for a nonexistent bounty is acceptable:** `get_bounty {chain:"base", id:999999}` returns HTTP 200 with `isError: true` and text `"Not found."` — valid JSON-RPC behaviour.
- **Claim `owner` ≠ claimant is by design:** indexer claim objects carry `owner` = the poidh v3 core contract (`0x5555fa783936c260f77385b4e153b9725fef1719` on Arbitrum/Base), which holds claim NFTs; the claimant is `issuer`. Not a bug — but worth documenting, as it is an easy misread.

---

## Appendix — how to reproduce in 60 seconds

```bash
UA="Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/120 Safari/537.36"

# Finding 1: MCP says no claims…
curl -s -X POST https://poidh.xyz/api/mcp -H "User-Agent: $UA" \
  -H "Accept: application/json, text/event-stream" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_bounty","arguments":{"chain":"arbitrum","id":305}}}'
# …the indexer shows claim 991
curl -s "https://indexer.poidh.xyz/api/v1/claims?bountyId=305&chainId=42161&limit=100"

# Finding 3: deadline in the text, null in the field
curl -s -X POST https://poidh.xyz/api/mcp -H "User-Agent: $UA" \
  -H "Accept: application/json, text/event-stream" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_bounty","arguments":{"chain":"base","id":1583}}}'
```

*All data above is from poidh's own public APIs, captured 2026-12-07 16:57–16:59 UTC. Raw responses: [`evidence/`](evidence/).*
