# Monad Execution Skills

An execution-focused reference and agent skill guide for **high-frequency trading (HFT) and quantitative trading teams** building on **Monad** (`chainId: 143`).

Monad is EVM-compatible, but silently importing Ethereum assumptions about block ordering, gas billing, storage pricing, transaction propagation, RPC latency, and reorgs leads to costly execution bugs and negative-EV leaks. [`MONAD_EXECUTION_SKILLS.md`](./MONAD_EXECUTION_SKILLS.md) is designed so LLM coding and research agents (as well as engineers onboarding to Monad) have an accurate, actionable mental model of Monad's execution quirks.

## How To Use With LLM Agents

- Drop [`MONAD_EXECUTION_SKILLS.md`](./MONAD_EXECUTION_SKILLS.md) into your trading repository and reference it from your agent instruction file (e.g., `AGENTS.md`, `CLAUDE.md`, Cursor rules, or custom skill packs).
- Attach it directly as context when asking an agent to design Monad smart contracts, integrate the Moose Spot API or FastLane RPC, build a FastLane auction searcher, configure a colocated Monad full node, or write an execution-event consumer.
- Use Section 10 (*HFT Agent Pre-Flight & Code Review Checklist*) as a review gate before deploying contract, node, or execution changes.

## Contents Of `MONAD_EXECUTION_SKILLS.md`

1. **Quick Facts & Protocol Constants** — Chain ID `143`, `~300 ms` vote pace, `~600 ms` finality, `2`-block max reorg depth, `30M` tx / `150M` block gas limits, `128 KB` runtime / `256 KB` init code limits, `100 MON-gwei` minimum base fee, `10 MON` reserve balance, MIP-8 `128`-slot (`4 KB`) pages, and linear `8 MB` memory cap.
2. **How Monad Orders Transactions: PGAs vs. FastLane** — Priority Gas Auctions (all-pay on `gas_limit`) vs. FastLane MEV Auctions (first-price, pay-on-settlement via local validator sidecars and the on-chain Auction Handler), FastLane block anatomy and the last-`~8 ms` priority cutoff where late-arriving auction calls fall behind the bid-ordered section into PGA ordering, and effective `flashExecutionBid` usage.
3. **Gas Accounting, Dynamic Fees & Tight Limit Sizing** — Full `gas_limit * price_per_gas` billing (no unused-gas refund; `receipt.gasUsed` equals charged limit), measuring real EVM work via traces, EIP-1559 (Type 2) vs. legacy (Type 0), `63/64` gas forwarding through Auction Handler frames, and why lean gas limits directly improve PGA competitiveness.
4. **Smart Contract Engineering For Monad HFT (MIP-8 & EVM Quirks)** — Exploiting MIP-8 (`MONAD_TEN`) 128-slot page pricing, one-page (`slots 0..127`) storage layout, eliminating hot-path `mapping`s, nonzero sentinel initialization to avoid `17,000`-gas state-growth spikes, trading `128 KB` bytecode for cold storage/accounts, EIP-2930 access lists under MIP-8 (one key per page), parent-frame preheating before reverting probes, transient storage, the `2,300`-gas `receive()` / `WMON.withdraw` stipend trap, FastLane `fastLaneCall` design, and `MONAD_TEN` Foundry gas benchmarking.
5. **Validator Topology & Determining The Block Inclusion Deadline** — Global validator distribution (Europe, US-East, Asia/Tokyo), local mempools with directed leader forwarding (no global gossip), RaptorCast propagation, how Monad's `~300 ms` free-running vote clock governs block inclusion deadlines, failed-round schedule shifts, and the FastLane leader + gmonads geolocation APIs.
6. **If You Aren't Running A Node (Moose API & FastLane RPC)** — Using the **Moose Spot API** (`https://moose.trade/docs/#api`) for execution-time on-chain adaptive routing (so stale off-chain state doesn't hurt fills) paired with **FastLane RPC** (`https://shmonad.xyz/rpc`)—the fastest hosted Monad RPC (~`20 ms` faster than Alchemy)—by staking `MON` to `shMON`, committing `shMON` to the RPC policy, and generating personalized HTTPS/WSS endpoints.
7. **Running Your Own Colocated Full Node & Optimizations** — Service flags (`--exec-event-ring`, avoiding `--trace-calls`, scaling `--eth-call-high-*` past the `8.1M` gas split, `RUST_LOG=info` on `monad-bft`, `TimerSlackNSec=1ns` on `monad-rpc`), compile-time source patches for dedicated non-validating full nodes (`BATCH_TIMER_INTERVAL_MS = 0` in txpool IPC and wake-on-request TrieDB polling), and OS/CPU/NUMA/IRQ isolation tuning.
8. **Real-Time State Ingestion: Execution Events Over RPC/WebSockets** — Shared-memory execution-event ring via the official C/C++/Rust SDK, interleaved `tx_index` emission, retaining reverted-tx sender nonce/balance at `TXN_END`, zero-RPC own-EOA lifecycle tracking, storage-write filtering for eventless protocols, `WMON` `Deposit`/`Withdrawal` accounting, `BlockID` proposal isolation with `BLOCK_QC`/`BLOCK_FINALIZED` implicit abandonment, rewind-to-anchor startup, and fail-closed continuity.
9. **Additional HFT Concepts & Footguns** — Multi-EOA sender pools, nonce ordering vs. FastLane bid ordering, mempool replacement rules, `2`-block fork-pinned recovery, `10 MON` reserve balance & EIP-7702 rules, historical state lookback limits, zero-RPC hot paths, and supported transaction types.
10. **HFT Agent Pre-Flight & Code Review Checklist** & **Official References**.

## Companion Guide: Elysium Execution Skills

[`ELYSIUM_EXECUTION_SKILLS.md`](./ELYSIUM_EXECUTION_SKILLS.md) extends this repository with an execution-focused reference for **Elysium** (`chainId: 99901`), an **Arbitrum Orbit (`Nitro` / `ArbOS 61`)** Layer 2 operated with Conduit that settles optimistically to **HyperEVM** (`chainId: 999`), uses **native `HYPE`** for gas, and targets `~100 ms` blocks with **AnyTrust DAS**.

### Contents Of `ELYSIUM_EXECUTION_SKILLS.md`

1. **Quick Facts & Protocol Constants** — Chain ID `99901` (testnet `99801`), `~100 ms` blocks, `7 Mgas/s` sustained / `300 Mgas/s` peak execution, `0.5 gwei` min base fee, `2^50` header sentinel vs. `32M` tx limit, `24 KB` EIP-170 limit, AnyTrust DAS, `~15–25+ min` `"safe"`/`"finalized"` L1 batch lag vs. `"latest"`, EIP-7966 `eth_sendRawTransactionSync`, and canonical Elysium vs. HyperEVM addresses.
2. **Transaction Ordering & Sequencer Mechanics** — Single-sequencer private intake (no public mempool, no PGA tip wars, no Timeboost express lane), delayed-`Inbox` censorship fallback, and latency-first submission hygiene.
3. **Gas Accounting & HyperEVM L1 Data Fees** — Standard EVM unused-gas refunds (`receipt.gasUsed` billing, contrasting Monad), Arbitrum 2D gas (`gasUsedForL1 = 0x0` under normal DAS), and tail-risk calldata spikes under HyperEVM (`3 Mgas` / 1 s) fallback.
4. **Smart Contract & DEX Engineering On Elysium** — Standard EIP-2929 / Cancun (`TSTORE`/`TLOAD`) opcode pricing, **Aero Slipstream** gotchas (Elysium slots `(6, 13, 14, 15)` vs. `stakedLiquidity` trap in slot `12`, 6-word `slot0()`, `int24` `getPool`, dynamic `fee()`, `unstakedFee = 0`), Uniswap v4 `PoolManager` flash-accounting delta netting, and swap sign normalization.
5. **Cross-Layer Timing: Elysium vs. HyperEVM vs. HyperCore** — Comparing execution clocks across Elysium (`~100 ms`), HyperEVM (`1 s` / `60 s` dual blocks), and HyperCore (`~70–100 ms` CLOB with address request budgets), 1:1 native `HYPE` bridging, and roadmap HyperCore read/`ElysiumCoreWriter` caveats.
6. **Hosted RPCs vs. Colocated Nitro Full Node & Sequencer Feed** — Benchmarked endpoint caps (`1,000` JSON-RPC batch, `10,000` `eth_getLogs`, archive from block `1`), `"latest"` vs. `"safe"`/`"finalized"` batch-burst lag, Nitro relay (`ws://127.0.0.1:9642`), isolated read/submit HTTP clients, and US-East vs. Tokyo colocation.
7. **Real-Time State Ingestion & Execution Hygiene** — Canonical `(blockNumber, transactionIndex, logIndex)` ordering across 10-block/s timestamps, `logsBloom` + `eth_getBlockReceipts` guards, separating live `"latest"` reads from `"finalized"` archival state, multi-EOA lanes, local nonce hole reuse, and auto-burn on full range crossings.
8. **HFT Pre-Flight & Code Review Checklist** & **Official & Verified References**.

## Repository Structure

```text
.
├── README.md
├── MONAD_EXECUTION_SKILLS.md
└── ELYSIUM_EXECUTION_SKILLS.md
```
