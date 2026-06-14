# Invariant Map

> Santa's List | 6 guards | 6 inferred | 4 not enforced on-chain

---

## 1. Enforced Guards (Reference)

Per-call preconditions. Heading IDs below (`G-N`) are anchor targets from x-ray.md attack surfaces.

#### G-1
`if (msg.sender != i_santa) revert SantasList__NotSanta()` · `SantasList.sol:100` · Restricts the `onlySanta` modifier to the deployer; the sole on-chain authority gate for list curation.

#### G-2
`if (s_theListCheckedOnce[person] != status) revert SantasList__SecondCheckDoesntMatchFirst()` · `SantasList.sol:134` · Forces the second pass to agree with the first, the intended "checked twice" consistency rule.

#### G-3
`if (block.timestamp < CHRISTMAS_2023_BLOCK_TIME) revert SantasList__NotChristmasYet()` · `SantasList.sol:148` · Time-locks present collection until the Christmas 2023 timestamp constant.

#### G-4
`if (balanceOf(msg.sender) > 0) revert SantasList__AlreadyCollected()` · `SantasList.sol:151` · Enforces one-NFT-per-address for the `collectPresent` path only (see I-4 for the gap).

#### G-5
`if (msg.sender != i_santasList) revert SantaToken__NotSantasList()` · `SantaToken.sol:22` · Gates ERC20 minting to the SantasList contract.

#### G-6
`if (msg.sender != i_santasList) revert SantaToken__NotSantasList()` · `SantaToken.sol:29` · Gates the ERC20 `burn` *entry* to SantasList; note the burned account is an argument, not the caller (see X-2).

---

## 2. Inferred Invariants (Single-Contract)

#### I-1

`Conservation` · On-chain: **Yes**

> SantaToken `totalSupply == Σ balanceOf[account]` — supply tracks the sum of balances.

**Derivation** — Δ-pair: `SantaToken.sol:25` (`_mint(to,1e18)` → `Δ(totalSupply)=+1e18, Δ(balanceOf[to])=+1e18`) ↔ `SantaToken.sol:32` (`_burn(from,1e18)` → `Δ(totalSupply)=-1e18, Δ(balanceOf[from])=-1e18`). Inherited solmate `_mint`/`_burn` semantics (UNVERIFIED — `solmate-bad` not checked out; see Forked Dependencies).

**If violated** — Token accounting desyncs from supply; present economics break.

---

#### I-2

`StateMachine` · On-chain: **No**

> A person's `s_theListCheckedOnce[person]` should only be set by Santa and should precede the twice-check.

**Derivation** — guard-lift: `checkList` (`SantasList.sol:121-124`) writes `s_theListCheckedOnce[person] = status` with NO `onlySanta` guard, whereas `checkTwice` (`SantasList.sol:133`) carries G-1. Write-site enumeration of `s_theListCheckedOnce`: single writer `checkList` — unguarded.

**If violated** — Any address can set its own first-pass status arbitrarily; the "must be checked by Santa" property fails.

---

#### I-3

`Bound` · On-chain: **No**

> Present-collection eligibility requires Santa to have set both lists to a matching NICE/EXTRA_NICE value.

**Derivation** — guard-lift: `collectPresent` (`SantasList.sol:154-164`) reads both `s_theListCheckedOnce` and `s_theListCheckedTwice`. Write-sites: `s_theListCheckedTwice` only via `checkTwice` (G-1 enforced); `s_theListCheckedOnce` via `checkList` (unguarded, per I-2). The "both set by Santa" precondition is only half-enforced.

**If violated** — The first-pass half of the eligibility predicate is attacker-writable.

---

#### I-4

`Bound` · On-chain: **No**

> Each address holds at most one Santa's List NFT ("1 NFT per address", per spec README:55).

**Derivation** — guard-lift: G-4 (`balanceOf(msg.sender) > 0`) guards `collectPresent`, but the other write-site of NFT balance — `_mintAndIncrement` (`SantasList.sol:180-182`) reached from `buyPresent` (`SantasList.sol:172-175`) — has NO `balanceOf` guard. Write-site enumeration of NFT mint: `{collectPresent→_mintAndIncrement (guarded), buyPresent→_mintAndIncrement (unguarded)}`.

**If violated** — An address can accumulate multiple NFTs via `buyPresent`, contradicting the spec invariant.

---

#### I-5

`Temporal` · On-chain: **Yes**

> No present is collectable before `CHRISTMAS_2023_BLOCK_TIME`.

**Derivation** — temporal: `require(block.timestamp >= CHRISTMAS_2023_BLOCK_TIME)` via `SantasList.sol:148` (checked-then-proceed). Constant `1_703_480_381` (`SantasList.sol:86`). Applies to `collectPresent` only — note `buyPresent` has NO time lock.

**If violated** — n/a on-chain for `collectPresent`; but the absence of the same check on `buyPresent` is the high-signal gap (see X-2).

---

#### I-6

`Conservation` · On-chain: **Yes**

> `s_tokenCounter` is monotonically non-decreasing and equals the count of NFTs ever minted.

**Derivation** — Δ-pair: every NFT mint passes through `_mintAndIncrement` (`SantasList.sol:181`, `_safeMint(msg.sender, s_tokenCounter++)`) → `Δ(s_tokenCounter)=+1` per mint, no decrement site exists.

**If violated** — Token-ID collision in `_safeMint` would revert; counter integrity is structurally maintained.

---

## 3. Inferred Invariants (Cross-Contract)

#### X-1

On-chain: **Yes**

> SantasList assumes it is the only minter/burner of SantaToken.

**Caller side** — `SantasList.sol:111` (`new SantaToken(address(this))`) and calls at `SantasList.sol:162` (`mint`), `SantasList.sol:173` (`burn`).

**Callee side** — `SantaToken.sol:22,29` — `i_santasList` is immutable, set once in constructor; G-5/G-6 enforce caller. No path to change `i_santasList`.

**If violated** — n/a; immutability makes this hold.

---

#### X-2

On-chain: **No**

> `buyPresent` is intended to charge the *caller* the present cost; `PURCHASED_PRESENT_COST = 2e18` is the stated price.

**Caller side** — `SantasList.sol:172-175` — `buyPresent(presentReceiver)` calls `i_santaToken.burn(presentReceiver)` then mints the NFT to `msg.sender`. The burned account is the **receiver argument**, not `msg.sender`.

**Callee side** — `SantaToken.sol:28-33` — `burn(from)` burns a hardcoded `1e18` from `from`, ignoring `PURCHASED_PRESENT_COST` (`SantasList.sol:88`, value `2e18`).

**If violated** — Caller pays nothing and burns a third party's tokens to mint themselves an NFT; the price constant (`2e18`) and the actual burn (`1e18`) also disagree.

---

## 4. Economic Invariants

#### E-1

On-chain: **No**

> One NFT via `buyPresent` should cost the buyer `PURCHASED_PRESENT_COST` (2e18) of their own SantaToken.

**Follows from** — X-2 (wrong account burned + amount mismatch) + I-1 (token conservation).

**If violated** — NFT supply via purchase is unbounded by the buyer's own holdings; present economics are not conserved against buyer balances.
