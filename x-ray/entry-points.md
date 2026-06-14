# Entry Point Map

> Santa's List | 6 entry points | 3 permissionless | 3 role-gated | 0 admin-only

---

## Protocol Flow Paths

### Setup (Santa)

`constructor()` ◄── deploys SantaToken, sets `i_santa = msg.sender` → `checkList(person, status)` → `checkTwice(person, status)` ◄── requires once-status already set to same value (G-2)

### User Flow

`[Santa setup above]` → [block.timestamp ≥ CHRISTMAS_2023_BLOCK_TIME] → `collectPresent()` ◄── requires once==twice∈{NICE,EXTRA_NICE} and `balanceOf(msg.sender)==0`
                                                                          └─→ EXTRA_NICE branch → `SantaToken.mint(msg.sender)`

`buyPresent(presentReceiver)` ◄── no time lock, no balance check → `SantaToken.burn(presentReceiver)` → mints NFT to `msg.sender`

### Token Authority (SantasList only)

`SantaToken.mint()` / `SantaToken.burn()` ◄── `msg.sender == i_santasList` (G-5/G-6); reachable only from `collectPresent` / `buyPresent`

---

## Permissionless

### `SantasList.checkList()`

| Aspect | Detail |
|--------|--------|
| Visibility | external |
| Caller | Anyone (spec intends Santa-only — no modifier present) |
| Parameters | `person` (user-controlled), `status` (user-controlled) |
| Call chain | `→ writes s_theListCheckedOnce[person]` |
| State modified | `s_theListCheckedOnce[person]` |
| Value flow | None |
| Reentrancy guard | no |

### `SantasList.collectPresent()`

| Aspect | Detail |
|--------|--------|
| Visibility | external |
| Caller | User |
| Parameters | none |
| Call chain | `→ SantasList._mintAndIncrement() → ERC721._safeMint()` ; EXTRA_NICE: `→ SantaToken.mint(msg.sender) → ERC20._mint()` |
| State modified | `s_tokenCounter`, ERC721 balances/owners; (EXTRA_NICE) SantaToken `totalSupply`/`balanceOf` |
| Value flow | NFT → msg.sender; (EXTRA_NICE) 1e18 SantaToken → msg.sender |
| Reentrancy guard | no (`_safeMint` triggers `onERC721Received` callback) |

### `SantasList.buyPresent()`

| Aspect | Detail |
|--------|--------|
| Visibility | external |
| Caller | Anyone |
| Parameters | `presentReceiver` (user-controlled) |
| Call chain | `→ SantaToken.burn(presentReceiver) → ERC20._burn()` ; `→ SantasList._mintAndIncrement() → ERC721._safeMint(msg.sender)` |
| State modified | SantaToken `totalSupply`/`balanceOf[presentReceiver]`, `s_tokenCounter`, ERC721 balances/owners |
| Value flow | 1e18 SantaToken burned from `presentReceiver`; NFT → `msg.sender` |
| Reentrancy guard | no |

---

## Role-Gated

### `i_santa` (deployer)

#### `SantasList.checkTwice()`

| Aspect | Detail |
|--------|--------|
| Visibility | external, `onlySanta` |
| Caller | Santa |
| Parameters | `person` (admin-controlled), `status` (admin-controlled) |
| Call chain | `→ writes s_theListCheckedTwice[person]` |
| State modified | `s_theListCheckedTwice[person]` |
| Value flow | None |
| Reentrancy guard | no |

### `i_santasList` (SantasList contract)

#### `SantaToken.mint()`

| Aspect | Detail |
|--------|--------|
| Visibility | external, internal `msg.sender == i_santasList` check |
| Caller | SantasList |
| Parameters | `to` (protocol-derived) |
| Call chain | `→ ERC20._mint(to, 1e18)` |
| State modified | `totalSupply`, `balanceOf[to]` |
| Value flow | 1e18 SantaToken → `to` |
| Reentrancy guard | no |

#### `SantaToken.burn()`

| Aspect | Detail |
|--------|--------|
| Visibility | external, internal `msg.sender == i_santasList` check |
| Caller | SantasList |
| Parameters | `from` (protocol-derived, but ultimately user-supplied via `buyPresent`) |
| Call chain | `→ ERC20._burn(from, 1e18)` |
| State modified | `totalSupply`, `balanceOf[from]` |
| Value flow | 1e18 SantaToken burned from `from` |
| Reentrancy guard | no |

---

## Admin-Only

None. There is no `Ownable`/`AccessControl`; the only privileged role is the immutable `i_santa` address used by `onlySanta`.
