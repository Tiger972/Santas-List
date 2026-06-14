# X-Ray Report

> Santa's List | 123 nSLOC | b81759a (`claude/kind-archimedes-2c23ss`) | Foundry | 14/06/26

---

## 1. Protocol Overview

**What it does:** An on-chain "naughty or nice" list where Santa marks addresses and NICE/EXTRA_NICE users mint a Christmas NFT (EXTRA_NICE also receive an ERC20 used to buy NFTs for others).

- **Users**: Santa (curates the list); end users (collect NFTs, buy presents).
- **Core flow**: Santa `checkList` → `checkTwice` an address, then after Christmas the address calls `collectPresent` to mint its NFT.
- **Key mechanism**: Two-pass status mapping (`once` + `twice`) gating a one-shot NFT mint; an ERC20 (`SantaToken`) as a present-purchasing currency.
- **Token model**: `SantasList` is itself an ERC721; `SantaToken` is an ERC20 mintable/burnable only by `SantasList`.
- **Admin model**: Single immutable `i_santa` (deployer). No timelock, no multisig, no pause, no upgradeability.

For a visual overview of the protocol's architecture, see the [architecture diagram](architecture.svg).

### Contracts in Scope

| Subsystem | Key Contracts | nSLOC | Role |
|-----------|--------------|------:|------|
| List & NFT | SantasList | 96 | Stores naughty/nice status; ERC721 mint + present logic |
| Currency | SantaToken | 22 | ERC20 minted to EXTRA_NICE, burned to buy presents |
| Metadata | TokenUri | 5 | Holds the static base64 `TOKEN_URI` string |

### How It Fits Together

The core trick: a two-pass list (`s_theListCheckedOnce` + `s_theListCheckedTwice`) must agree on a NICE/EXTRA_NICE status before an address can mint exactly one NFT after a fixed Christmas timestamp.

### Santa curates the list
```
Santa → SantasList.checkList(person, status)      // writes s_theListCheckedOnce  [NO modifier]
Santa → SantasList.checkTwice(person, status)     // onlySanta; requires once == status
        └─ writes s_theListCheckedTwice
```
*`checkList` carries no access modifier even though the second pass does.*

### User collects a present
```
User → SantasList.collectPresent()
        ├─ require block.timestamp >= CHRISTMAS_2023_BLOCK_TIME
        ├─ require balanceOf(msg.sender) == 0
        ├─ NICE       → _mintAndIncrement() → ERC721._safeMint(msg.sender)   // onERC721Received callback fires
        └─ EXTRA_NICE → _mintAndIncrement() + SantaToken.mint(msg.sender)
```
*`_safeMint` makes an external callback before the function returns; no reentrancy guard.*

### Anyone buys a present
```
Anyone → SantasList.buyPresent(presentReceiver)
          ├─ SantaToken.burn(presentReceiver)     // burns 1e18 from the RECEIVER, not the caller
          └─ _mintAndIncrement() → ERC721._safeMint(msg.sender)   // no time lock, no balance check
```
*Payment account and beneficiary diverge; the present-cost constant is 2e18 but the burn is 1e18.*

---

## 2. Threat & Trust Model

### Protocol Threat Profile

> Protocol classified as: **Token Distribution / NFT mint** with **ERC20 currency** characteristics

Signals: ERC721 mint gated by a status mapping, an ERC20 mint/burn pair, time-locked claim. No oracle, no AMM, no lending — adversaries are access-control abusers and self-dealing claimants rather than flash-loan/oracle actors.

### Actors & Adversary Model

| Actor | Trust Level | Capabilities |
|-------|-------------|-------------|
| Santa (`i_santa`) | Trusted (immutable, set at deploy) | `checkTwice` (sets second-pass status). All actions instant; no timelock/pause. Cannot be rotated. |
| SantaToken minter (`i_santasList`) | Trusted (immutable) | Sole mint/burn authority over SantaToken; reachable only through SantasList flows. |
| User / Anyone | Untrusted | `collectPresent`, `buyPresent`, and — due to a missing modifier — `checkList` (sets first-pass status for any address). |

**Adversary Ranking** (ordered by threat level for this protocol type):

1. **Self-dealing claimant** — an ordinary caller who can write list state and/or mint NFTs/tokens to themselves outside the intended Santa-gated flow.
2. **Griefer** — a caller who can destroy another address's SantaToken balance without consent.
3. **Compromised Santa** — single immutable key; if lost or malicious, second-pass curation is fully controlled with no recovery.

See [entry-points.md](entry-points.md) for the full permissionless entry point map.

### Trust Boundaries

- **`onlySanta` gate** — `SantasList.sol:99-104` (G-1) protects `checkTwice` only; the parallel first-pass writer `checkList` sits *outside* this boundary. *Git signal: access_control area touched in 2 of 2 source commits.*
- **SantaToken authority** — `SantaToken.sol:22,29` (G-5/G-6) is immutable and sound, but `burn`'s target is an argument, so the boundary protects *who calls* not *whose tokens* are burned.
- **Time lock** — `CHRISTMAS_2023_BLOCK_TIME` (G-3) bounds `collectPresent` but not `buyPresent`.

### Key Attack Surfaces

- **`checkList` access control** &nbsp;&#91;[I-2](invariants.md#i-2), [I-3](invariants.md#i-3)&#93; — `SantasList.sol:121-124` writes first-pass status with no `onlySanta` modifier while `checkTwice` has one; worth tracing whether the first-pass half of `collectPresent` eligibility is attacker-writable.

- **`buyPresent` payer vs. beneficiary** &nbsp;&#91;[X-2](invariants.md#x-2), [E-1](invariants.md#e-1)&#93; — `SantasList.sol:172-175` burns from `presentReceiver` and mints the NFT to `msg.sender`; worth confirming who is intended to pay and whether a third party's balance can be consumed without consent.

- **Present-cost constant mismatch** &nbsp;&#91;[X-2](invariants.md#x-2)&#93; — `PURCHASED_PRESENT_COST = 2e18` (`SantasList.sol:88`) is never read; the actual burn is a hardcoded `1e18` (`SantaToken.sol:32`). Worth confirming the intended price.

- **One-NFT-per-address only half-enforced** &nbsp;&#91;[I-4](invariants.md#i-4), [G-4](invariants.md#g-4)&#93; — the `balanceOf` guard is on `collectPresent` but not on the `buyPresent → _mintAndIncrement` path (`SantasList.sol:180-182`); worth checking against the spec's "1 NFT per address" claim.

- **`_safeMint` reentrancy window** &nbsp;&#91;[I-6](invariants.md#i-6)&#93; — `SantasList.sol:181` calls `_safeMint` (ERC721 `onERC721Received` callback) with no `nonReentrant`; worth tracing whether re-entry before/after `s_tokenCounter++` or the `balanceOf` check matters.

- **Compromised/immutable Santa** — `i_santa` (`SantasList.sol:81,110`) cannot be rotated and has no pause; the surface is the key itself, not any single function.

### Protocol-Type Concerns

**As a Token Distribution / NFT mint:**
- Status overwrite freedom: `checkList`/`checkTwice` can rewrite status with no one-shot latch (`SantasList.sol:122,137`) — eligibility is mutable up to collection time.
- EXTRA_NICE double reward path: `collectPresent` mints both NFT and 1e18 SantaToken (`SantasList.sol:158-163`) — confirm the status predicates partition NICE vs EXTRA_NICE as intended.

### Temporal Risk Profile

**Deployment & Initialization:**
- `constructor` deploys `SantaToken` and fixes `i_santa`/`i_santasList` immutably (`SantasList.sol:109-112`) — no initializer front-running surface, but also no recovery if the deploying key is wrong.

**Market Stress:** n/a — no price-dependent logic.

### Composability & Dependency Risks

**Dependency Risk Map:**

> **OpenZeppelin ERC721** — via `SantasList is ERC721` / `_safeMint`
> - Assumes: standard ERC721 mint + `onERC721Received` callback semantics
> - Validates: `balanceOf` guard on collect path only
> - Mutability: Immutable (submodule)
> - On failure: revert (safe-mint to non-receiver reverts)

> **solmate-bad ERC20** — via `SantaToken is ERC20` (`@solmate=lib/solmate-bad`)
> - Assumes: standard `_mint`/`_burn`/`balanceOf` semantics
> - Validates: NONE at SantasList level beyond caller gate
> - Mutability: Forked/internalized library named "solmate-bad" — **could not verify** (submodule not checked out)
> - On failure: unknown — the fork name itself signals intentional divergence from upstream solmate

**Token Assumptions** *(unvalidated)*:
- SantaToken: `burn(from)` assumes `from` has ≥1e18; if not, behavior depends on the unverified `solmate-bad` `_burn` (standard solmate reverts on underflow).

---

## 3. Invariants

> ### 📋 Full invariant map: **[invariants.md](invariants.md)**
>
> A dedicated reference file contains the complete invariant analysis — do not look here for the catalog.
>
> - **6 Enforced Guards** (`G-1` … `G-6`) — per-call preconditions with predicate / location / purpose
> - **6 Single-Contract Invariants** (`I-1` … `I-6`) — Conservation, Bound, StateMachine, Temporal
> - **2 Cross-Contract Invariants** (`X-1` … `X-2`) — SantasList ↔ SantaToken authority and burn accounting
> - **1 Economic Invariant** (`E-1`) — present-purchase cost conservation
>
> The **On-chain=No** blocks (I-2, I-3, I-4, X-2, E-1) are the high-signal ones — each is simultaneously an invariant and a potential bug. Attack-surface bullets above cross-link directly into the relevant blocks.

---

## 4. Documentation Quality

| Aspect | Status | Notes |
|--------|--------|-------|
| README | Present | `README.md` (~33KB) — acts as the spec; states roles, statuses, "1 NFT per address", and scope |
| NatSpec | ~3 annotations | Function-level comments on `checkList`/`checkTwice`/`collectPresent`; sparse `@param` coverage |
| Spec/Whitepaper | Present (in README) | Behavior of `collectNFT`/`buyPresent`, actor model, known-issue notes |
| Inline Comments | Adequate | Layout guide + ASCII art; logic comments present |

Spec note (per spec): README calls the fourth status `UNKNOWN`, but the code enum (`SantasList.sol:69-74`) names it `NOT_CHECKED_TWICE` — naming divergence worth confirming.

---

## 5. Test Analysis

| Metric | Value | Source |
|--------|-------|--------|
| Test files | 2 | File scan (always reliable) |
| Test functions | 15 | File scan (always reliable) |
| Line coverage | Unavailable — `forge` not installed (exit 127) | Coverage tool |
| Branch coverage | Unavailable — `forge` not installed (exit 127) | Coverage tool |

### Test Depth

| Category | Count | Contracts Covered |
|----------|-------|-------------------|
| Unit | 15 | SantasList (primary) |
| Stateless Fuzz | 0 | none |
| Stateful Fuzz (Foundry) | 0 | none |
| Stateful Fuzz (Echidna) | 0 | none |
| Stateful Fuzz (Medusa) | 0 | none |
| Formal Verification (Certora) | 0 | none |
| Formal Verification (Halmos) | 0 | none |

### Gaps

- No fuzz testing of any kind — the accounting gaps (X-2, I-4) are exactly the class a stateful fuzzer would surface.
- No invariant/formal harness for the "1 NFT per address" and token-conservation properties (I-1, I-4).
- 15 detected unit test functions exist; coverage metrics unavailable because the toolchain is not installed (not a sign of absent tests).

---

## 6. Developer & Git History

> Repo shape: normal_dev — ~273 source lines arrived in one bulk import (`bdac8b7`) with a small subsequent docs commit; 2 of 11 commits touch source over a 221-day span.

### Contributors

| Author | Commits | Source Lines (+/-) | % of Source Changes |
|--------|--------:|--------------------|--------------------:|
| Patrick Collins | 1 | +273 / -0 | 99.6% |
| PatrickAlphac | 1 | +1 / -1 | 0.4% |
| Equious | (merge/no source) | — | — |

### Review & Process Signals

| Signal | Value | Assessment |
|--------|-------|------------|
| Unique contributors | 3 | Small team |
| Merge commits | 0 of 11 | No merge commits — likely no peer-review gate |
| Repo age | 2023-11-23 → 2024-07-01 | ~7 months |
| Recent source activity (30d) | 0 commits | Quiet |
| Test co-change rate | 50% | Of source-changing commits, half also touched tests (co-modification, not coverage) |

### File Hotspots

| File | Modifications | Note |
|------|-------------:|------|
| src/SantasList.sol | 2 | Highest churn; carries all access-control + fund-flow logic |
| src/TokenUri.sol | 1 | Static metadata |
| src/SantaToken.sol | 1 | ERC20 mint/burn |

### Security-Relevant Commits

| SHA | Date | Subject | Score | Key Signal |
|-----|------|---------|------:|------------|
| bdac8b7 | 2023-11-29 | Update main (#1) | 7 | accounting/balance logic; spans access_control + fund_flows |
| 91c8f8c | 2023-12-01 | updated buypresent docs | 5 | spans access_control + fund_flows (docs-only on buyPresent) |

### Dangerous Area Evolution

| Security Area | Commits | Key Files |
|--------------|--------:|-----------|
| access_control | 2 | src/SantasList.sol |
| fund_flows | 2 | src/SantasList.sol |

### Forked Dependencies

| Library | Path | Upstream | Status | Notes |
|---------|------|----------|--------|-------|
| solmate-bad | lib/solmate-bad | Solmate (transmissions11) | Internalized fork | Name signals intentional modification; submodule not checked out — divergence could not be verified. Treat the ERC20 base as untrusted until diffed against upstream. |

### Security Observations

- **Single-developer dominance** — Patrick Collins authored 99.6% of source lines (`bdac8b7`).
- **No peer-review signal** — 0 merge commits across 11 total.
- **Hotspot = risk concentration** — all access-control and fund-flow logic lives in the single most-churned file, `SantasList.sol`.
- **Forked ERC20 base** — dependency is literally named `solmate-bad`; upstream security fixes will not propagate and modifications are unverified here.
- **Bulk import** — source landed in one commit, so pre-import evolution is invisible; review the import as net-new code.

### Cross-Reference Synthesis

- **`SantasList.sol` is #1 in churn AND attack-surface priority** — `checkList`, `buyPresent`, and `collectPresent` all live here → highest-leverage review target.
- **`solmate-bad` fork + token accounting gap (X-2)** → verify both the SantasList burn-accounting AND the underlying `_burn` semantics before trusting SantaToken conservation (I-1).

---

## X-Ray Verdict

**FRAGILE** — Unit tests exist but there is no fuzz/invariant/formal coverage, the access-control model has a writer (`checkList`) outside the only trust gate, and the sole admin role is an immutable key with no timelock or pause.

**Structural facts:**
1. 123 nSLOC across 3 in-scope contracts; single immutable admin (`i_santa`), no proxy/upgradeability.
2. 6 entry points: 3 permissionless (`checkList`, `collectPresent`, `buyPresent`), 3 role-gated; 0 admin-config functions.
3. 15 unit test functions, 0 fuzz/invariant/formal harnesses; coverage tool not runnable in this environment.
4. ERC20 base is an internalized fork named `solmate-bad` whose divergence from upstream could not be verified.
5. One developer authored 99.6% of source in a single bulk-import commit; 0 merge commits.
