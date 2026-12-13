# Elysium Execution Skills (HFT & Quant Trading Guide)

Use this guide when designing, writing, reviewing, optimizing, or debugging
smart contracts, execution pipelines, and node infrastructure for high-frequency
and quantitative trading on **Elysium** (`chainId: 99901`).

Elysium is an **Arbitrum Orbit (Nitro / ArbOS 61)** Layer 2 rollup operated with
Conduit that settles optimistically to **HyperEVM** (`chainId: 999`) rather than
Ethereum, uses **native `HYPE`** for gas, and targets **`~100 ms` blocks** with
**AnyTrust Data Availability (DAS)**. Many execution bugs, wrong gas models,
indexer drifts, and negative-EV leaks come from blindly importing either
Ethereum L1 mempool assumptions or Monad execution assumptions (such as
non-refundable `gas_limit` billing, FastLane auctions, or MIP-8 storage pages).

---

## 1. Quick Facts & Protocol Constants

| Property | Elysium Mainnet Value | Trading Implication |
| --- | --- | --- |
| Chain ID | `99901` (`0x1863d`; testnet `99801`) | Never reuse Ethereum, Arbitrum One (`42161`), HyperEVM (`999`), or Monad (`143`) chain IDs or token addresses. |
| Rollup Stack | Arbitrum Orbit (`Nitro` / `ArbOS 61`, `arbOSVersion() = 116`) | Operated with Conduit; Cancun (`TSTORE`/`TLOAD`) enabled. |
| Settlement Layer (L1) | HyperEVM (`chainId: 999`) | Optimistic batches post to HyperEVM `SequencerInbox` (~15–25+ min burst cadence); ~24 h optimistic withdrawal challenge window. |
| RPC Finality Tags (`"safe"` / `"finalized"`) | Lags `"latest"` by **~15–25+ min (`~9,000–11,000+` blocks)** | `eth_getBlockByNumber("finalized")` matches `"safe"` and advances in batch bursts with HyperEVM `SequencerInbox` postings. **Never poll `"finalized"` or `"safe"` for live trading**; read `"latest"` (or a local Nitro node/feed) for `~100 ms` updates and reserve `"finalized"` for archival backfills and settlement checks. |
| Native Gas Token | `HYPE` (18 decimals, 1:1 from HyperEVM) | Bridged natively with no wrapping hop; Elysium `WHYPE` is `0xba876237b0f021a6c6d852d6c26e107997cc5e81` (differs from HyperEVM's `0x5555...5555`). |
| Block Time | `~100 ms` target (`109.7 ms` empirical mean over 10k blocks) | Up to 9–10 consecutive L2 blocks share the same integer Unix `block.timestamp` (seconds); never key caches or bars on timestamp alone. |
| Block Header `gasLimit` | `1,125,899,906,842,624` (`2^50` Nitro sentinel) | **Do not parse `block.gasLimit` as a tx/block limit.** Query `ArbGasInfo(0x6c).getGasAccountingParams()` instead. |
| ArbOS Gas Params (`0x6c`) | `speedLimitPerSecond = 7,000,000`, `gasPoolMax = 32,000,000`, `maxTxGasLimit = 32,000,000` (peak spec `~300 Mgas/s`) | Single tx cannot exceed `32M` gas; sustained load above `7 Mgas/s` pushes `baseFeePerGas` above the `0.5 gwei` floor even when burst blocks run up to `30–32M` gas. |
| Minimum Base Fee | `0.5 gwei` (`500,000,000` wei) | Verified via `ArbGasInfo.getMinimumGasPrice()`; typical quiet blocks trade at `0.5000–0.5004 gwei`. |
| Gas Billing Basis | Standard EVM `receipt.gasUsed * effectiveGasPrice` + `gasUsedForL1` | **Unused gas IS refunded** (unlike Monad). Under normal AnyTrust DAS, `gasUsedForL1 = 0x0`; under DAS fallback, L1 calldata gas applies. |
| Data Availability | AnyTrust DAS (Conduit-operated at launch) with HyperEVM fallback | Zero parent-chain calldata fee in normal operation; sudden calldata fee spike if DAS falls back to HyperEVM (`3 Mgas` / 1 s small blocks). |
| Runtime Bytecode Limit | `24,576` bytes (EIP-170) | Unlike Monad's `128 KB` limit; keep trading contracts lean and modular. |
| Supported Tx Types | `0`, `1`, `2`, plus **EIP-7966 (`eth_sendRawTransactionSync`)** | Prefer Type `2` (EIP-1559). `eth_sendRawTransactionSync` is supported on Elysium RPC for single-RTT receipt delivery. |
| Block 1 / Nov 9 Anchor | Block `1` = `2026-10-19T12:00:00Z`; `2026-11-09T00:00:00Z` = block `2,803,022` | Full historical archive state verified back to block `1`. |

### Canonical System Precompiles, Tooling & Bridges

| Component | Address | Notes |
| --- | --- | --- |
| `ArbSys` (L2 precompile) | `0x0000000000000000000000000000000000000064` | `arbBlockNumber()`, `arbOSVersion()`, `sendTxToL1()` L2→HyperEVM messages. |
| `ArbOwnerPublic` (L2 precompile) | `0x000000000000000000000000000000000000006B` | Public chain-owner / gas-parameter view getters. |
| `ArbGasInfo` (L2 precompile) | `0x000000000000000000000000000000000000006C` | `getPricesInWei()`, `getPricesInArbGas()`, `getMinimumGasPrice()`, `getGasAccountingParams()`, `getL1BaseFeeEstimate()`. |
| `ArbRetryableTx` (L2 precompile) | `0x000000000000000000000000000000000000006E` | HyperEVM→Elysium retryable ticket redemption. |
| `NodeInterface` (virtual RPC) | `0x00000000000000000000000000000000000000C8` | RPC-only `gasEstimateComponents(address,bool,bytes)` for splitting L2 vs L1 gas estimates. |
| `Multicall3` | `0xcA11bde05977b3631167028862bE2a173976CA11` | Verified deployed (`3,808` runtime bytes). |
| `Permit2` | `0x000000000022D473030F116dDEE9F6B43aC78BA3` | Canonical Uniswap Permit2. |
| `CREATE2` (Arachnid) / `CreateX` | `0x4e59b44847b379578588920cA78FbF26c0B4956C` / `0xba5Ed099633D3B313e4D5F7bdc1305d3c28ba5Ed` | Deterministic deployments. |
| Elysium `GatewayRouter` / `WHYPEGateway` | `0x61EbbC3A29f1970aF2Ce862bA9c5364832E14d17` / `0xb916e67307ad52955d37B6C123CF1A79c10855B6` | L2 side of canonical HyperEVM↔Elysium bridges (`ERC20Gateway`: `0x5DC84e4Cb0F9082246E92a5585C5395592B1aF1f`). |
| HyperEVM (`999`) Anchor Contracts | `Rollup`: `0x508C173dFe5F737B3493195Bf785d71fA76fD217` / `Inbox`: `0xce59f8B65ad41C9DAE4c07A0571a39824bD92cff` / `SequencerInbox`: `0x7f3Ff53aecB87261206ad3bDc27A88b6D8420fa6` | Plus `Bridge` (`0x503D57...`), `Outbox` (`0xeC6B10...`), `GatewayRouter` (`0x5D24f7...`), `WHYPEGateway` (`0x4ADeEc...`), `MirrorGateway` (`0x9a8560...`), `HyperCoreDepositFactory` (`0x9aD263...`). |

### Canonical Elysium Tokens (`99901`) vs. HyperEVM (`999`)

| Asset | Elysium (`99901`) Address | HyperEVM (`999`) Address | Decimals |
| --- | --- | --- | ---: |
| Native `HYPE` | `0x0000000000000000000000000000000000000000` | `0x0000000000000000000000000000000000000000` | `18` |
| `WHYPE` | `0xba876237b0f021a6c6d852d6c26e107997cc5e81` | `0x5555555555555555555555555555555555555555` | `18` |
| `USDC` | `0xb47c4c8f73f009cc0c0d3f92b388d13e293f0b65` | `0xb88339cb7199b77e23db6e890353e22632ba630f` | `6` |
| `USDT0` (`USD₮0`) | `0x3bde42a1da8f1d95564f2c4a51a0cf73a725674c` | `0xb8ce59fc3717ada4c02eadf9682a9e934f625ebb` | `6` |
| `kHYPE` | `0x248888d396a546a69a188f3deb476964e581e9d0` | `0xfd739d4e423301ce9385c1fb8850539d657c296d` | `18` |
| `KNTQ` | `0xe45a355d9e9cad2ad85f2d03e3ee3102a036acf0` | `0x000000000000780555bd0bca3791f89f9542c2d6` | `18` |
| `UBTC` | `0xe9c29585eae4b9a55b02a9605aea892b40d972e8` | `0x9fdbda0a5e284c32744d2f17ee5c74b284993463` | `8` |
| `UETH` | `0x7a66a75fe41bc26867c17fe1bc7d1c076ebd4ecd` | `0xbe6727b535545c67d5caa73dea54865b92cf7907` | `18` |
| `USOL` | `0xd78ec40ac7412069ca0f223413c7e5e1d18f4315` | `0x068f321fa8fb9f0d135f290ef6a3e2813e1c8a29` | `9` |
| `PURR` | `0x46b131573ca7c2674b652bbeb7fc16d530396aec` | `0x9b498c3c8a0b8cd8ba1d9851d40d186f1872b44e` | `18` |

---

## 2. Transaction Ordering & Sequencer Mechanics (Arbitrum Orbit / Nitro)

Before tuning gas bids, RPC connections, or cancellation logic, understand how
Elysium orders transactions differently from both Ethereum L1 and Monad:

### Single-Sequencer FCFS Intake & No Public Mempool

Elysium launches with a **single Conduit-operated sequencer** using neutral
ordering with **no public mempool** and **no Timeboost / express-lane MEV
auction**:

1. **Private RPC Intake (No Global Gossip):** Transactions sent via
   `eth_sendRawTransaction` or `eth_sendRawTransactionSync` go directly to the
   Conduit RPC edge and forward privately into the sequencer—never into a
   public gossip txpool where third-party searchers can read and sandwich
   pending swaps.
2. **FCFS Latency Races Replace PGAs:** Unlike Monad's Priority Gas Auctions
   (PGAs) or FastLane `flashExecutionBid` top-of-block auctions, paying a massive
   priority tip on Elysium does **not** let you jump ahead of transactions
   already sequenced in an earlier `100 ms` block or bypass wire latency. Live
   Aero swaps routinely land with `maxPriorityFeePerGas = 0x0` at the
   `0.5 gwei` base-fee floor.
3. **No Privileged Express Lanes (Timeboost Nuance):** Standard Arbitrum chains
   historically experimented with Timeboost (a 60 s sealed-bid auction granting
   an express lane with a ~200 ms speed bump on other txs, later sunset on
   Arbitrum One in favor of priority ordering). Elysium launched explicitly
   without an express-lane auction—relying on neutral FCFS / priority-neutral
   sequencing at launch.
4. **Censorship Resistance Fallback:** Users can force-include L2 transactions
   through the HyperEVM delayed `Inbox` (`0xce59f8B65ad41C9DAE4c07A0571a39824bD92cff`)
   on chain `999`, though delayed-inbox paths are far too slow for HFT.

| Dimension | Elysium (`99901` Orbit/Nitro) | Monad (`143` BFT) |
| --- | --- | --- |
| Mempool visibility | **Private sequencer intake** (no public mempool) | Local leader txpool + directed forwarding |
| Dominant competition | **Wire latency to Conduit sequencer** (`~100 ms` blocks) | **PGA tip wars** & **FastLane `bidAmount`** (`~300 ms` blocks) |
| Express lane / MEV auction | None at launch (neutral ordering) | FastLane top-of-block auction (`~8 ms` cutoff) |
| Zero priority tip (`0 gwei`) | **Accepted** at `0.5 gwei` floor | Competes poorly in PGA; only viable inside FastLane section |
| Gas billing on success | **Actual `gasUsed` only** (unused gas refunded) | **Full submitted `gas_limit`** (zero refund) |
| Perceived confirmation | `~300 ms` soft-confirmed (`"latest"` / `eth_sendRawTransactionSync`); `~15–25+ min` HyperEVM batch (`"safe"` / `"finalized"`) | `~300 ms` vote / `~600 ms` finality |

### Practical Ordering Implications for Trading Bots

- **Stop over-tipping, start minimizing network RTT:** Bidding `50 gwei`
  priority fees on Elysium will not reliably buy top-of-block placement ahead of
  a lower-latency rival who reached the sequencer 15 ms earlier. Keep
  `maxPriorityFeePerGas` minimal (`0–0.05 gwei` quiet, small bump only during
  local base-fee spikes) and focus engineering effort on colocating near the
  sequencer and ingesting the Nitro Sequencer Feed.
- **Keep `maxFeePerGas` comfortably above `0.5 gwei`:** While quiet blocks sit
  near `0.5003 gwei`, sustained gas above `7 Mgas/s` (`speedLimitPerSecond`)
  pushes `baseFeePerGas` upward. A typical `maxFeePerGas` ceiling of `1.0–5.0 gwei`
  protects against temporary spikes without costing extra on quiet blocks
  (because EIP-1559 only charges `min(maxFeePerGas, baseFee + priorityFee)`).
- **Avoid blind spam:** Even though unused gas is refunded on success, a
  failed swap or late transaction that executes and reverts on-chain still burns
  actual gas up to the revert point. Gate aggressive swaps locally with live
  post-fee rate checks and use non-reverting post-only guards (emitting a
  cancellation/rejection event instead of reverting) for passive quoting.

---

## 3. Gas Accounting & HyperEVM L1 Data-Fee Component

### Standard EVM Unused-Gas Refund (Critical Contrast vs. Monad)

On Elysium (Arbitrum Nitro / ArbOS 61), transaction billing follows **standard
EVM refund semantics** plus Arbitrum's L1 data component:

```text
gas_paid = (l2_execution_gas_used + gas_used_for_l1) * effective_gas_price
receipt.gasUsed = l2_execution_gas_used + gas_used_for_l1
```

Verified directly on a live public Elysium Aero Slipstream swap (`tx 0x68cdc0ed...7906b`):
- Submitted `gas` (`gas_limit`): `1,345,738` (`0x1488ca`)
- `receipt.gasUsed`: `860,185` (`0xd2019` — **36.1% unused gas refunded**)
- `receipt.effectiveGasPrice`: `500,000,000` wei (`0.5 gwei`)
- `receipt.gasUsedForL1`: `0` (`0x0`)
- Total fee paid: `860,185 * 0.5e-9 HYPE = 0.00043009 HYPE` (`~$0.0258` at `$60` HYPE)

Consequences for gas limit sizing:

- **Explicit safety headroom is cheap on success:** Setting `350,000` gas for a
  direct swap, `450,000` for a single passive `mint` placement, and `650,000`
  for an atomic `burn + mint` quote replacement does **not** burn the unused
  margin on confirmed trades.
- **EOA balance reservation still binds on `gas_limit`:** The sequencer checks
  upfront that the sending EOA holds `gas_limit * maxFeePerGas + value`. Never
  set arbitrary `10,000,000` gas limits or you reduce effective EOA concurrency
  and can trip `insufficient funds` on bursts.
- **Reverts still burn consumed gas:** If an on-chain swap reverts after walking
  several initialized ticks, all gas spent prior to `REVERT` is lost. Size
  `sqrtPriceLimitX96` tightly and avoid multi-hop speculative routes when direct
  single-pool execution suffices.

### Arbitrum 2D Gas Model & AnyTrust DAS vs. HyperEVM Fallback

Arbitrum Nitro expresses parent-chain data posting costs as extra L2 gas units
(`gasUsedForL1`), billed at the current L2 `effectiveGasPrice`:

```text
gasUsedForL1 = ceil(L1_data_fee_wei / L2_effective_gas_price)
L1_data_fee_wei ≈ per_l1_calldata_unit * brotli_compressed_tx_units
```

Empirically on Elysium mainnet (`ArbGasInfo` at `0x6c`, block `22,991,561`):

- `getMinimumGasPrice()` -> `500,000,000` wei (`0.5 gwei`).
- `getPricesInArbGas()` -> `(perL2Tx = 0, perL1CalldataUnit = 0, perStorageAllocation = 20,000)`.
- `eth_estimateGas` on `Multicall3.getBlockNumber()` -> **`21,499` gas**
  (confirming near-zero L1 overhead).
- Live receipts show **`gasUsedForL1 == 0x0`** because Elysium runs **AnyTrust
  DAS** (`Conduit`-operated Data Availability Server at launch), posting only a
  compact Data Availability Certificate (DAC) to HyperEVM `SequencerInbox`
  (`0x7f3Ff53aecB87261206ad3bDc27A88b6D8420fa6`).

**Operational tail risk — AnyTrust DAS fallback to HyperEVM:**

If the AnyTrust DAS committee/server fails to sign a batch certificate, Nitro
automatically falls back to **posting full Brotli-compressed calldata batches**
directly to HyperEVM (`chainId: 999`). Because HyperEVM small blocks cap at
only **`3,000,000` gas per ~1 s block** (and big blocks `30,000,000` gas every
60 s), HyperEVM L1 gas prices can spike rapidly during market volatility:

1. In fallback mode, `gasUsedForL1` jumps sharply and scales **inversely** with
   `L2GasPrice` (if Elysium sits at `0.5 gwei` while HyperEVM spikes, each byte
   consumes proportionally *more* L2 gas units).
2. Always include calldata/L1 headroom in `gas_limit` (especially if `gasUsedForL1`
   on recent receipts turns nonzero), keep swap/limit calldata compact (`uint64 cloid`,
   packed arrays), and monitor `receipt.gasUsedForL1` and
   `ArbGasInfo(0x6c).getPricesInArbGas()` off the hot path.

### `gasLimit` Sentinel vs. `speedLimitPerSecond`

A common Nitro footgun is misreading `eth_getBlockByNumber("latest")`:

- `block.gasLimit` reports `1,125,899,906,842,624` (`2^50`), which is a Nitro
  protocol constant—**not** a usable block capacity.
- Query `ArbGasInfo(0x6c).getGasAccountingParams()` for the true operational
  bounds:
  - `speedLimitPerSecond = 7,000,000` (congestion-pricing target before base fee climbs above `0.5 gwei`)
  - `gasPoolMax = 32,000,000` (available burst pool)
  - `maxTxGasLimit = 32,000,000` (hard single-transaction ceiling)

---

## 4. Smart Contract & DEX Engineering on Elysium

### Standard EIP-2929 / Cancun EVM Economics (No MIP-8 Pages)

Unlike Monad (`128 KB` bytecode, `128`-slot MIP-8 disk pages, `8,100` cold
`SLOAD`), Elysium executes standard EVM / Cancun opcode pricing inside Nitro:

| Operation / Limit | Ethereum / Elysium (ArbOS 61) | Monad (`MONAD_TEN`) | Engineering Implication on Elysium |
| --- | --- | --- | --- |
| Runtime code size limit | `24,576` bytes (EIP-170) | `131,072` bytes (`128 KB`) | Do not inline massive static tables that breach `24 KB`; split cold admin logic into periphery contracts. |
| Cold / warm account access | `2,600` / `100` | `10,100` / `100` | EIP-2930 access lists save only `200` gas/address (skip unless needed). |
| Cold / warm `SLOAD` | `2,100` / `100` per slot | `8,100` / `100` per 128-slot page | Neighboring slots do **not** warm each other; still pack related fields into one `bytes32` word (`uint160 + int24 + ...`). |
| `SSTORE` (`0 -> nonzero`) | `20,000` (+ `2,100` cold) | `27,900` cold page high-water | Zero-to-nonzero writes cost `20k` per slot; `nonzero -> 0` earns standard EVM gas refunds (capped at 20% of tx gas). |
| `TSTORE` / `TLOAD` (EIP-1153) | `100` / `100` | `100` / `100` | Supported (Cancun live; Uniswap v4 uses it natively). Use for reentrancy locks and callback deltas. |
| `2,300`-gas `receive()` trap | Safe for 1 warm read (`2,100` cold still fits `2,300`) | Reverts on any cold read (`8,100 > 2,300`) | Still keep `receive() external payable {}` storage-free and pay out `HYPE` via `call{value: amount}("")`. |

### Dominant Elysium DEX Protocols & Engineering Differences

Verified directly against Elysium mainnet (`block 22,989,705`, DefiLlama, and
on-chain `eth_getStorageAt` / `eth_getLogs`):

| Venue | Verified Contract / Factory | 24h Vol / TVL Snapshot | Storage & ABI Behavior vs. Vanilla Uni v3/v4 |
| --- | --- | --- | --- |
| **Aero Slipstream** (`CLPool`) | `CLFactory`: `0xefd7a089d3057f05189b05f74ffcf30610c42891`<br>`SwapFeeManager`: `0x5a9f120acf3d18830ddc423001b2ec151f7586fb`<br>`NFTPositionMgr`: `0x4857db576ee0e45f10525ec59527bfd10beec60b` | `$3.69M` / `$2.01M` (31 pools) | **Non-vanilla storage `(6, 13, 14, 15)`** (slot `12` is `stakedLiquidity`), dynamic `fee()`, `unstakedFee = 0`, 6-word `slot0()`, `getPool(address,address,int24)` (`0x28af8d0b`). |
| **Uniswap v4** (`PoolManager`) | `PoolManager`: `0xe2e105d3f7209a9da11f83ccf3e7398a753823f1` | `$2.97M` / `$8.54M` | Standard Uni v4 `StateLibrary` (`POOLS_SLOT = 6`, `extsload`). Mix of hookless static-fee pools (`HYPE/KNTQ 0.3%`, `HYPE/USDC 0.3%`, `HYPE/kHYPE 0.01%`) and hooked dynamic-fee pools (`0x800000`). |
| **Metric V1** | PropAMM router | `$2.51M` / `$508k` | Active PropAMM; good taker route, opaque quoting logic. |
| **Montra** | Hook/Router: `0x6b1216a40b65c83e9c9e18a562c446697b8cf8ec` | `$2.28M` | Hooked Uni v4 / PropAMM on `PoolManager`. |
| **Ramses CL V2** | `Factory`: `0x29cd8852ff040cfe74fb20277a121ed1293afb41` | `$2.07M` / `$948k` (737 pools) | `getPool(address,address,int24)` (`0x28af8d0b`), **custom diamond storage** (slots `0` and `4` are zero); dynamic fee (`350–1,063` pips). |
| **Uniswap v3** | `Factory`: `0x1707327f626496a7b5b3872e7e4d2879df7d7a9f` | `$36k` / `$39k` (598 pools) | Standard Uni v3 slots `(0, 4, 5, 6)`; negligible liquidity vs Aero / Uni v4 / Ramses. |

#### Critical Aero Slipstream Gotchas (Verified On-Chain)

Do **not** point a vanilla Uniswap v3 indexer or storage reader at Aero
Slipstream pools without overriding these five structural and ABI differences
verified across `0x5ecB73050f35D8bD67231512C3bef91ad0b3dcc7` (`WHYPE/KNTQ`, `ts=200`),
`0x97796d80b6a1db78632f7451196b04f307329eb6` (`USDC/WHYPE`, `ts=100`), and
`0x4d5cca6bf05af4fd6c59714b2f7caa6dbfeeca79` (`USDC/KNTQ`, `ts=200`):

1. **Storage Slot Offset `(6, 13, 14, 15)` vs. Uni v3 `(0, 4, 5, 6)`:**
   - Slot `0`: `factory`, Slot `1`: `token0`, Slot `2`: `token1`, Slot `3`: `gauge`,
     Slot `4`: `nft`, Slot `5`: `factoryRegistry`.
   - **Slot `6` (`slot0`)**: `sqrtPriceX96` (low 160 bits) and `tick` (bits `160..183`)
     keep identical bit-packing to Uni v3 (existing `slot0` bit-decoders work
     unchanged once reading slot `6`), while omitting `feeProtocol`.
   - **Slot `12` (`stakedLiquidity` — common trap):** holds `uint128 stakedLiquidity`
     in the low 128 bits, with `lastUpdated` and `tickSpacing` packed above it.
     On 100%-staked pools (such as `WHYPE/KNTQ` `0x5ecB...`), `stakedLiquidity == liquidity`,
     masking slot-12 bugs; on mixed pools (such as `USDC/WHYPE` `0x9779...` and
     `USDC/KNTQ` `0x4d5c...`, or any pool with unstaked active-quoting positions),
     reading slot `12` **undercounts active liquidity**.
   - **Slot `13` (`liquidity` + `maxLiquidityPerTick`)**: active `uint128 liquidity`
     lives in the low 128 bits (`bytes[16:32]`, matching Uni v3 slot `4`),
     with `uint128 maxLiquidityPerTick` in the high 128 bits.
   - **Slot `14` (`ticks`)**: `mapping(int24 => TickInfo)`, word `+0` packs
     `liquidityGross` (low 128 bits) and `liquidityNet` (high 128 bits).
   - **Slot `15` (`tickBitmap`)**: `mapping(int16 => uint256)`.
   - *Cross-chain warning:* Slipstream slot offsets differ across deployments—for
     example, Base Aerodrome Slipstream (`8453`) uses `(6, 16, 17, 18)` (with
     `stakedLiquidity` in slot `15`), whereas Elysium (`99901`) uses
     `(6, 13, 14, 15)` (with `stakedLiquidity` in slot `12`). Always verify
     storage slots per chain.
2. **`factory.getPool` Signature Uses `int24 tickSpacing`:**
   - Slipstream uses `getPool(address,address,int24)` (`0x28af8d0b`), **not**
     Uni v3's `getPool(address,address,uint24)` (`0x1698ee82`, which returns
     `address(0)`). Supported tick spacings on Elysium Aero: `[1, 10, 50, 100, 150, 200, 250]`.
3. **6-Word `slot0()` ABI Return:**
   - Calling `slot0()` returns `(uint160 sqrtPriceX96, int24 tick, uint16 observationIndex, uint16 observationCardinality, uint16 observationCardinalityNext, bool unlocked)` — **6 words**, omitting Uni v3's 7th `uint8 feeProtocol` word.
4. **Dynamic `fee()` + Unstaked Fee Retention:**
   - `pool.fee()` is dynamically controlled by `swapFeeManager` (`0x5a9f...86fb`,
     observed changing `2168 -> 2158` pips on `WHYPE/KNTQ` and `501` pips on
     `USDC/WHYPE`). Poll `fee()` periodically rather than assuming a static fee.
   - `unstakedFee()` is **`0` across all 31 Aero pools on Elysium**: unstaked
     positions keep **100% of swap fees** via `collect()` (zero `xAERO`
     emissions), whereas positions staked in `CLGauge` forfeit 100% of swap fees
     to `gaugeFees` (`veAERO` voters) in exchange for `xAERO`. Active quoting
     contracts must remain **unstaked**.
5. **Logs Match Uni v3:**
   - `Swap` (`0xc42079f94a6350d7e6235f29174924f928cc2ac818eb64fed8004e115fbcca67`),
     `Mint` (`0x7a53080ba414158be7ec69b987b5fb7d07dee101fe85488f0853ae16239d0bde`),
     and `Burn` (`0x0c396cd989a39f4459b5fa1aed6a9a8dcdbc45908acfd67e028cd568da98982c`)
     keep identical `topic0` hashes and ABI layouts to Uni v3 (`CollectFees`
     `0x205860e6...` tracks gauge fee sweeps).

#### Active CLMM Executor Custody & Call Patterns

When building active CLMM quoting/taking on Elysium (both Aero/Uni v3 and
hookless Uni v4):

- **Pre-funded executor custody:** Hold `HYPE` (native `address(0)` for Uni v4)
  and ERC-20 inventory (`WHYPE`, `USDC`, `KNTQ`) inside an owner-only custody
  executor contract while keeping **only gas `HYPE`** on the hot signing EOA.
  This isolates gas expenditures from trading inventory and PnL accounting.
- **Native `HYPE` vs. `WHYPE`:** Uniswap v4 pools (`HYPE/USDC`, `HYPE/KNTQ`,
  `HYPE/kHYPE`) use `currency0 = address(0)` natively, avoiding `WHYPE`
  wrap/unwrap calls; Aero Slipstream and Uni v3 pools always use `WHYPE`
  (`0xba876237b0f021a6c6d852d6c26e107997cc5e81`).
- **Non-reverting post-only guards:** Check `slot0().tick` inside the
  mint/modify callback (`isBuy ? tickUpper <= currentTick : tickLower > currentTick`
  for straight pools; flipped for inverted pools) and emit a non-reverting
  rejection event on a confirmed receipt instead of reverting. This eliminates
  opaque revert tracing and preserves the parent resting position during
  atomic quote replacements.
- **Flash-accounting delta netting (Uni v4):** Execute burn and mint inside a
  single `PoolManager.unlock()` callback, netting `currency0`/`currency1` deltas
  once before settling (`settle()` / `take()`), saving ~100k+ gas and halving
  ERC-20 transfers vs. separate cancel + submit transactions.
- **Swap sign discipline:** Remember Uni v3 / Aero `Swap` events report
  **pool-perspective** deltas (`amount0 > 0` = pool received token0), while Uni v4
  `PoolManager` `Swap` events report **caller-perspective** deltas (`amount0 > 0`
  = swapper received token0). Normalize both to a single convention inside your
  executor and off-chain parser.

---

## 5. Cross-Layer Timing: Elysium vs. HyperEVM vs. HyperCore

Strategies trading Elysium against Hyperliquid's L1 (`HyperEVM` + `HyperCore`)
span **three distinct execution clocks and latency regimes**:

| Layer | Chain / Engine | Block Time | Capacity / Limits | Gas Token | Typical Liquidity & Role |
| --- | --- | --- | --- | --- | --- |
| **Elysium** | `99901` (Arbitrum Orbit) | `~100 ms` (`109.7 ms` avg) | `32 Mgas/tx`, `7 Mgas/s` target / `300 Mgas/s` peak | Native `HYPE` (`0.5 gwei` min) | Active CLMM (`Aero`, `Uni v4`, `Ramses`), PropAMMs (`Metric`, `Montra`), sub-second DeFi execution. |
| **HyperEVM** | `999` (HyperBFT dual-block EVM) | `~1 s` small (`983 ms` avg) / `60 s` big | `3,000,000` gas (small) / `30,000,000` gas (big) | Native `HYPE` (`WHYPE = 0x5555...`) | Deepest on-chain spot HYPE TVL (`Project X WHYPE/USDC 0.05%` `$13.8M TVL / $27.3M 24h`, `Nest`, `HyperSwap`, `KittenSwap`); Elysium L1 settlement anchor. |
| **HyperCore** | Hyperliquid L1 CLOB | `~70–100 ms` | `10,000 + 1/USDC` address request cap (1 req/10s when exhausted) | Zero gas (`USDC` margin / spot) | True global HYPE price discovery (`HYPE` perp `159`, `@107` `HYPE/USDC`, `@334` `KNTQ/USDC`, `@336` `KHYPE/USDC`); primary delta hedge venue. |

### Cross-Layer Bridging & Precompile Mechanics

1. **1:1 Native `HYPE` Bridging (HyperEVM ↔ Elysium):**
   - Deposits from HyperEVM (`Inbox` / `GatewayRouter`) credit native `HYPE`
     1:1 on Elysium after L1 inclusion + retryable execution (seconds to ~1 min);
     ERC-20s route via `ERC20Gateway` / `WHYPEGateway` or `MirrorGateway` for
     Elysium-native tokens.
   - Optimistic withdrawals from Elysium back to HyperEVM (`ArbSys.sendTxToL1`
     -> `Outbox`) require the **~24 h challenge period** (`Rollup` on HyperEVM),
     though fast third-party liquidity bridges can rebalance inventory sooner.
   - **Never conflate addresses across layers:** `WHYPE` (`0xba87...` vs
     `0x5555...`), `USDC` (`0xb47c...` vs `0xb883...`), and `KNTQ` (`0xe45a...`
     vs `0x0000...c2d6`) all have **different contract addresses** on `99901` vs `999`.
2. **HyperCore Read Precompile & `ElysiumCoreWriter` (Post-Launch Upgrade):**
   - Elysium's roadmap (~4 weeks post-mainnet) adds:
     - **HyperCore Market-Data Precompile:** Co-located Hyperliquid node state
       exposed directly inside Elysium EVM execution (`~70 ms` HyperCore block
       granularity, `~150–350 ms` EVM freshness) for ordinary call gas without
       external oracle pushes.
     - **`ElysiumCoreWriter` Predeploy:** Allows Elysium contracts to emit
       asynchronous trade-only order intents (`~100 ms`) executed on HyperCore by
       designated keepers holding an API/trade-only agent key (cannot withdraw).
   - **HFT Caveat:** For off-chain cross-venue market makers, **always ingest
     HyperCore WebSockets (`bbo` / `l2` / `trades`) directly and submit hedges
     straight to HyperCore WS** rather than bouncing hedges through an Elysium
     transaction + `ElysiumCoreWriter` keeper hop (which adds an entire sequencer
     round trip + keeper relay delay). Reserve on-chain precompiles for
     smart-contract vaults, dynamic-fee hooks, and atomic on-chain solvers.

---

## 6. Hosted RPCs vs. Colocated Orbit/Nitro Full Node & Sequencer Feed

### Verified Hosted RPC Landscape & Rate Limits

Measured against Elysium mainnet (`block 22,981,823..22,992,388`):

| Endpoint / Provider | HTTP RTT (from AU via SYD edge) | WebSocket (`newHeads` / `logs`) | EIP-7966 `Sync` | Verified Hard Limits |
| --- | --- | --- | --- | --- |
| Public Kinetiq HTTP (`https://rpc.elysium.kinetiq.xyz`) | `135.5 ms` median (`130.8–165.6 ms`) | **No** (`401 invalid rpc key` on WSS) | **Yes** | `1,000` JSON-RPC batch max (`1,001 -> HTTP 413 -32600`); `10,000` logs/query (`-32005`); full archive from block `1`. |
| Conduit Authenticated (`https://rpc-elysium-mainnet.t.conduit.xyz/<RPC_KEY>`) | `133.5–151.4 ms` median across valid keys | **Yes** (`~100–125 ms` `newHeads`, `logs` sub OK) | **Yes** | Same `1,000` batch cap and `10,000` `eth_getLogs` cap; full archive from block `1`. |
| Alchemy (`https://elysium-mainnet.g.alchemy.com/v2/<API_KEY>`) | Provider-dependent | Documented (`wss://...`) | Verify per tier | Account-tier CU limits apply. |

**Observed `eth_getLogs` quirk:** Filtering to an active pool address shows **no
hard block-range cap** up to `22,000,000` blocks as long as matching logs stay
`<= 10,000` (e.g., `200,000` blocks on the Aero pool returned `736` logs cleanly),
whereas unfiltered queries hit the `10,000` log cap around ~`1,100` blocks
(`8,526` logs in `1,000` blocks -> `-32005` error at `2,000` blocks). Chunk
backfills dynamically (e.g. `1,000–10,000` blocks per pool filter, halving on
`-32005`).

**Observed `"latest"` vs. `"safe"` / `"finalized"` Block Tag Lag (`~15–25+` Minutes):**
- On Elysium mainnet (`99901`), `eth_getBlockByNumber("finalized")` tracks `"safe"`
  (returning the exact same block/hash) and lags `"latest"` (soft-confirmed
  sequencer blocks) by **~15–25+ minutes (`~9,000–11,000+` blocks)**—e.g.
  `latest = 23,926,706` (`ts = 1797166964`) vs. `safe == finalized = 23,915,611`
  (`ts = 1797165307`, an `11,095`-block / `1,657 s` gap), advancing in
  multi-thousand-block step bursts whenever a batch posts to HyperEVM
  `SequencerInbox` (`0x7f3Ff53aecB87261206ad3bDc27A88b6D8420fa6`).
- **Operational consequence:** **Never poll `"finalized"` or `"safe"` for live
  trading, BBO state, or nonce tracking**—your market view will stall for
  15–25+ minutes between L1 batch posts. Query `"latest"` (or subscribe to
  `newHeads` / local Nitro node / Sequencer Feed) for `~100 ms` execution, and
  reserve `"finalized"` for canonical historical backfills and L1 settlement
  verification.

### Why Graduate to a Local Orbit/Nitro Full Node & Sequencer Feed Relay

Hosted Cloudflare-fronted RPCs add TLS/Anycast edge latency, share `eth_call`
compute across tenants, and can exhibit brief head skew behind load balancers.
Running a colocated **Nitro Full Node + Feed Relay** gives three decisive
upgrades:

1. **Nitro Sequencer Feed Ingestion (Port `9642`):**
   - Run an `offchainlabs/nitro-node` relay (`--entrypoint relay`) connected to
     the upstream sequencer feed (`--node.feed.input.url=...`) and expose an
     uncompressed local stream on `ws://127.0.0.1:9642`.
   - Your Nitro full node consumes this feed directly (`--node.feed.input.url=ws://127.0.0.1:9642`),
     reconstructing soft-finality blocks locally as soon as the sequencer signs
     each `100 ms` batch message—eliminating `eth_getLogs` HTTP polling overhead.
   - **Feed vs. Execution Nuance:** The Nitro Sequencer Feed streams **signed,
     ordered L2 transaction payloads** (`BroadcastMessage`), **not** post-execution
     EVM event logs. For state changes (`Swap` ticks, `Mint`/`Burn` deltas,
     Aero dynamic `fee()`), either:
     - Subscribe to your **local Nitro node's** in-datacenter WebSocket
       (`ws://127.0.0.1:8546` `newHeads` + `logs`), where execution completes
       sub-millisecond after feed arrival; or
     - Decode known swap calldata directly off port `9642` as an early
       predictive signal, always reconciling authoritative `slot0`/nonces against
       your local Nitro node's committed block state.
2. **Zero Head-of-Line Blocking Across Transports:**
   - Separate connections strictly by role:
     - **Sequencer Feed / Local WS (`newHeads` + `logs`):** real-time block and
       pool event ingestion.
     - **Dedicated Read HTTP Client:** startup snapshots, block-pinned `eth_call`s,
       `eth_getStorageAt` bitmap verification, and `eth_getBlockReceipts`.
     - **Dedicated Submit HTTP Client (`eth_sendRawTransactionSync`):** raw
       signed transaction broadcast only—never share a connection pool with heavy
       `eth_getLogs` backfills or `eth_call` batches.
3. **Host & OS Tuning for `100 ms` Blocks:**
   - Lock `cpufreq` governor to `performance` and disable deep `cpuidle` C-states
     (`> 10–20 µs` exit latency).
   - Pin the strategy live loop (`--busy-poll --pin-cpu N`) to an isolated core
     with sibling SMT thread idle, and keep Nitro node/relay threads + NIC IRQs
     off that core.
   - Place the host strategically: **US-East (`us-east-1`)** minimizes RTT to
     Conduit's sequencer (`<5–10 ms` typical) for pure on-chain races, while
     **Tokyo (`ap-northeast-1`)** minimizes RTT to HyperCore/HyperEVM validators
     for HyperCore-hedged strategies (because HyperCore hedge latency dominates
     passive CLMM quoting RTT on 60–200 bps tick spacings).

---

## 7. Real-Time State Ingestion & Execution Hygiene

### Multi-Block Ordering, Finality Lag & Lagging-LB Guards

1. **Never Key on `block.timestamp`:**
   - Verified across Elysium blocks `22,992,383..22,992,388`: **6+ blocks inside
     100 ms windows share the exact same Unix second (`1797055991`)**.
   - Always maintain strict canonical order by `(blockNumber, transactionIndex, logIndex)`
     and pair with local monotonic receive timestamps (`received_ts_ns`) for
     markout and latency attribution.
2. **Verify Empty `eth_getLogs` via `logsBloom` + `eth_getBlockReceipts`:**
   - Hosted load-balanced endpoints can occasionally serve a block header before
     that backend finishes indexing logs, returning `[]` falsely.
   - Before trusting an empty `eth_getLogs` response for a block where
     `logsBloom` could match your pool/executor (or where your own transaction
     landed), verify against `eth_getBlockReceipts(blockHash)` and confirm the
     reconstructed receipt blooms match `header.logsBloom`. Fail closed if
     retries exhaust.
3. **Pin Multi-Slot Reads to a Single Block Hash:**
   - When seeding CLMM tick bitmaps (`slot0`, `liquidity`, `tickBitmap`, `ticks`)
     via batched `eth_getStorageAt` (`<= 1,000` items/batch), always pass the
     exact hex `blockNumber` or `blockHash` across every batch so a `100 ms`
     block advance mid-seed never mixes pre-swap and post-swap ticks.
4. **Separate Soft-Confirmed Live Reads (`"latest"`) from Settlement Tracking (`"finalized"`):**
   - Route live quotes, taker pricing, `Auto-Burn` triggers, and EOA nonce
     checks through `"latest"` (or local Nitro / Sequencer Feed state).
   - Route canonical market-data archiving, bounded backfills (`START_BLOCK..finalized`),
     and L1 cross-chain settlement audits through `"finalized"` (which equals
     `"safe"` and trails `"latest"` by `~15–25+ min` / `~9,000–11,000+` blocks).

### Multi-EOA Sender Pools, Local Nonces & Auto-Burn Safety

- **Isolate EOA Lanes:** At `100 ms` blocks, a single stalled nonce halts every
  subsequent order behind it. Separate:
  - *Lane A:* Active passive `Quoter` (`mint` / `burn` / atomic quote replacement)
  - *Lane B:* `Aggressor` IOC swaps & urgent out-of-range auto-burn cancels
  - *Lane C:* Cold owner / custody `withdraw` & rebalance EOA
  (If using an owner-only custody executor contract, whitelist multiple hot EOAs
  or run independent non-blocking sender loops per whitelisted signer.)
- **Local Nonce Allocation & Hole Reuse:**
  - Fetch `eth_getTransactionCount(eoa, "pending")` once at startup (refusing to
    start if `pending > latest` so orphaned prior-run txs cannot land).
  - Allocate nonces monotonically locally. If nonce `k` is rejected before
    reaching the sequencer while `k+1` is already in flight, **reuse hole `k`**
    instead of refetching `"pending"` (which could re-issue `k+1`). Only reset
    and await all in-flight sends quiesced on an explicit chain nonce-mismatch
    error.
- **EIP-7966 + `eth_sendRawTransaction` Timeout Fallback:**
  - Send via `eth_sendRawTransactionSync`; if the node times out (`error.code == 4`)
    or drops an edge HTTP connection, resend the identical signed raw bytes once
    via `eth_sendRawTransaction` (idempotent `"already known"`) and poll
    `eth_getTransactionReceipt(txHash)` up to a strict pending timeout (e.g.,
    `25–30 s`) before halting safely.
- **Auto-Burn on Full Range Crossing:**
  - On every pool `Swap` event (`Swap` on Aero/Uni v3 or `PoolManager` `Swap`
    filtered by `poolId` on Uni v4), check whether `pool_tick` crossed strictly
    past a resting LP position's far edge (`pool_tick < tickLower` for resting
    below spot, `pool_tick >= tickUpper` for resting above spot). Immediately
    fire an async burn/cancel to lock in the fill and accrued LP fees before a
    mean reversion unwinds the position.
- **Token & `WHYPE` Wrap Accounting:**
  - `WHYPE` (`0xba876237b0f021a6c6d852d6c26e107997cc5e81`) emits `Deposit` and
    `Withdrawal` on wrap/unwrap rather than ERC-20 `Transfer`. Track both if
    monitoring executor balances from logs.

---

## 8. HFT Pre-Flight & Code Review Checklist

Before deploying trading infrastructure, contracts, or recorders to Elysium:

- **Protocol, Gas & Ordering**
  - [ ] Chain ID is `99901`, native gas is `HYPE` (`0.5 gwei` min base fee), and
        `gasUsed` accounting reflects **actual gas used (unused refunded)** plus
        `gasUsedForL1` (`0x0` under normal AnyTrust DAS).
  - [ ] Transactions use **Type 2 (`EIP-1559`)** with `maxFeePerGas` headroom
        above `0.5 gwei` (`1.0–5.0 gwei`) and minimal `maxPriorityFeePerGas`
        (`0–0.05 gwei`), respecting `maxTxGasLimit = 32,000,000` (not the `2^50`
        block header sentinel).
  - [ ] Gas sizing and EOA balances tolerate an AnyTrust DAS fallback to
        HyperEVM calldata (`3 Mgas` small blocks / `30 Mgas` 60 s big blocks) by
        monitoring `receipt.gasUsedForL1` and `ArbGasInfo(0x6c)`.
  - [ ] Hot execution does not rely on PGA bidding wars or Timeboost express
        lanes; latency optimization targets sequencer proximity and EIP-7966
        `eth_sendRawTransactionSync`.
- **Smart Contracts & DEX Integration**
  - [ ] Contracts stay under the **`24,576`-byte EIP-170** bytecode limit and use
        standard EIP-2929 storage optimization (packing words, `TSTORE`/`TLOAD`
        for transient callback/reentrancy state).
  - [ ] **Aero Slipstream** indexers/adapters read Elysium slots **`(6, 13, 14, 15)`**
        (not Uni v3 `(0, 4, 5, 6)`, not Elysium slot `12` which holds `stakedLiquidity`,
        and not Base Aerodrome's `(6, 16, 17, 18)`), decode **6-word `slot0()`**,
        call `getPool(address,address,int24)` (`0x28af8d0b`), refresh dynamic
        `fee()`, and keep active-quoting LP positions **unstaked**
        (`unstakedFee == 0` -> 100% swap fee retention).
  - [ ] **Uniswap v4** integrations target `PoolManager` `0xe2e105d3f7209a9da11f83ccf3e7398a753823f1`,
        exclude hooked / dynamic-fee (`0x800000`) pools unless explicitly modeled,
        and normalize caller-perspective `Swap` signs vs. Aero/Uni v3's
        pool-perspective signs.
  - [ ] Custody executor holds pre-funded trading inventory (`HYPE`, `WHYPE`,
        `USDC`, `KNTQ`), emits non-reverting post-only rejection events on stale
        checks, and uses atomic single-`unlock()` burn-and-mint replacements.
- **Cross-Layer, Node & Ingestion**
  - [ ] Token addresses are never mixed across **Elysium (`99901`)** and
        **HyperEVM (`999`)** (`WHYPE`: `0xba87...` vs `0x5555...`; `USDC`:
        `0xb47c...` vs `0xb883...`; `KNTQ`: `0xe45a...` vs `0x0000...c2d6`).
  - [ ] Live pricing, quoting, and EOA nonces read **`"latest"`** (or local Nitro
        node / Sequencer Feed), never **`"finalized"`** or **`"safe"`** (which
        lag by `~15–25+ min` / `~9,000–11,000+` blocks in `SequencerInbox`
        bursts); reserve `"finalized"` for archival backfills and settlement checks.
  - [ ] Event ordering keys strictly on `(blockNumber, transactionIndex, logIndex)`
        because up to 10 blocks/s share identical Unix `block.timestamp`.
  - [ ] JSON-RPC batches stay `<= 1,000` (`413` at `1,001`), `eth_getLogs`
        filters keep responses `<= 10,000` logs (`-32005`), public WSS is not
        relied upon (`401`), and empty head logs are verified via `logsBloom` +
        `eth_getBlockReceipts`.
  - [ ] Production setups graduate from hosted HTTP polling to a local Nitro
        full node + Sequencer Feed relay (`ws://127.0.0.1:9642`), isolated HTTP
        read vs. sync-send clients, local nonce hole reuse, and auto-burn on full
        LP range crossings.

---

## 9. Official & Verified References

- Elysium Documentation (`What is Elysium` & Architecture): https://elysium.kinetiq.xyz/docs/what-is-elysium
- Elysium Public JSON-RPC (HTTP only): `https://rpc.elysium.kinetiq.xyz`
- Elysium Blockscout Explorer / Stats API: https://elysium.kinetiq.xyz (`?module=stats&action=ethsupply` API endpoint; web routes use challenge protection)
- Conduit RPC Portal (Authenticated HTTP & WSS): https://app.conduit.xyz/rpc-keys (`https://rpc-elysium-mainnet.t.conduit.xyz/<RPC_KEY>`, `wss://rpc-elysium-mainnet.t.conduit.xyz/<RPC_KEY>`)
- Alchemy Elysium Docs Pattern: `https://elysium-mainnet.g.alchemy.com/v2/<API_KEY>`
- Arbitrum Nitro Feed Relay Docs: https://docs.arbitrum.io/run-a-node/run-feed-relay
- Arbitrum Fast Feed & Sequencer Feed Overview: https://docs.arbitrum.io/how-arbitrum-works/priority-gas-auction/fast-feed
- Arbitrum Nitro 2D Gas & `ArbGasInfo` / `NodeInterface`: https://docs.arbitrum.io/build-decentralized-apps/how-to-estimate-gas
- Arbitrum Precompile Reference (`ArbSys`, `ArbGasInfo`, `ArbRetryableTx`): https://docs.arbitrum.io/build-decentralized-apps/precompiles/overview
- EIP-7966 (`eth_sendRawTransactionSync`): https://eips.ethereum.org/EIPS/eip-7966
- Hyperliquid Developer Docs (HyperEVM / HyperCore API & Rate Limits): https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api
