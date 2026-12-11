# Changelog

All notable changes to the StreamingFast Firehose fork of bnb-chain/reth-bsc are documented here.

This changelog covers Firehose-specific changes only. For upstream changes, see the
[bnb-chain/reth-bsc repository](https://github.com/bnb-chain/reth-bsc).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## v1.0.0-fh3.1-2

### Fixed

- Fixed a restart crash loop (`BSC startup recovery: missing saved finalized header #N`) on nodes
  that prune header history (e.g. `--minimal`): once the saved startup checkpoint ages out of the
  retained headers, startup now advances to the current finalized block instead of failing.
  Backport of [bnb-chain/reth-bsc#686](https://github.com/bnb-chain/reth-bsc/pull/686), fixing
  [bnb-chain/reth-bsc#677](https://github.com/bnb-chain/reth-bsc/issues/677).

### Notice

- `v1.0.0` migrates the datadir on first open: it adds RocksDB column families
  (`BlockAccessListBlockNumbers`, `BlockAccessLists`) that `v0.1.x` cannot open. A datadir opened by
  any `v1.0.0-*` image cannot be rolled back to `v0.1.x`; restore from a backup or another node instead.

## v1.0.0-fh3.1-1

### Fixed

- Fixed the `v1.0.0-fh3.1` image never being published: its full-LTO build ran out of memory on
  the standard GitHub runner. The image now builds on the 16-core runner
  ([#18](https://github.com/streamingfast/reth-bsc/pull/18)). The code is identical to
  `v1.0.0-fh3.1`, which has no image or binary; use this release instead.

## v1.0.0-fh3.1

### Changed

- Merged upstream `v1.0.0`, which moves the execution client from reth 2.2.0 to reth 2.8.0 and
  adds full validator support. The reth pin moves to `streamingfast/reth` `bnb-v1.0.0-fh3.1`
  (bnb-chain/reth `v1.0.0`) and the `alloy-evm` patch to `streamingfast/evm` `v0.39.0-sf`, both
  pinned by commit. No hardfork is added; `ACTIVATIONS.md` lists the fork-gated changes.
- A coinbase-signed, zero-price transaction to TokenManager, Staking or StakeCredit is now traced
  as a body transaction, as upstream executes it there to match go-bsc (bnb-chain/reth-bsc#537).

### Fixed

- A mandatory system transaction that fails now closes its Firehose transaction with the error
  before the block is rejected (bnb-chain/reth-bsc#592).

### Removed

- The cherry-picked fork-recovery stale-head guard (bnb-chain/reth-bsc#588), replaced by
  upstream's own near-head admission check for announced blocks.

## v0.1.4-hotfix-fh3.1-1

### Fixed

- Fixed the Firehose last irreversible block (LIB) running ahead of the real finalized head while
  the node catches up through staged sync. Blocks replayed by the pipeline Execution stage now
  advertise the node's finalized head as LIB, or the block itself when it is at or below the
  finalized block, instead of always advertising themselves as final. The reth pin moves to
  `streamingfast/reth` `bnb-v0.1.4-fh3.1-1`, which brings the fix
  ([streamingfast/reth#114](https://github.com/streamingfast/reth/pull/114), port of
  [streamingfast/reth#110](https://github.com/streamingfast/reth/pull/110)). Live sync is
  unaffected, as the forkchoice updates already carry a real finalized hash.

## v0.1.4-hotfix-fh3.1

### Fixed

- Merged upstream `v0.1.4-hotfix`, which fixes the legacy state-root calculation that could
  compute a wrong root under specific trie conditions and make the node reject a valid block.
  The reth pin moves to `streamingfast/reth` `bnb-v0.1.4-fh3.1`, which tracks bnb-chain/reth
  `v0.1.4`. The Firehose block is unchanged.

## v0.1.4-fh3.1

### Changed

- Merged upstream `v0.1.4`, which schedules the mainnet Jenner hardfork (BEP-718) at
  2026-12-08 02:30:00 UTC (`1796697000`), matching bnb-chain/bsc `v1.8.2`. Mainnet nodes must
  run this release before then. Jenner's effect on the Firehose block is unchanged from
  `v0.1.3-fh3.1` and listed in `ACTIVATIONS.md`. The reth pin stays on `streamingfast/reth`
  `bnb-v0.1.3-fh3.1-2`.

## v0.1.3-fh3.1-3

### Fixed

- Fork recovery now skips heads more than 64 blocks below the local tip, so a stale fork block
  announced through `NewBlockHashes` no longer makes the engine rebuild old state from the
  database and stall block import for 5 minutes. Cherry-picked from
  [bnb-chain/reth-bsc#588](https://github.com/bnb-chain/reth-bsc/pull/588).

## v0.1.3-fh3.1-2

### Changed

- The node no longer installs a Firehose execution extension (ExEx). `FIRE INIT` and the
  genesis block are now emitted once the node's components are built, before the consensus
  engine starts, and the node stops writing the ExEx write-ahead log (and its
  `WAL contains too many blocks` warning). The reth pin moves to `streamingfast/reth`
  `bnb-v0.1.3-fh3.1-2`.

## v0.1.3-fh3.1-1

### Changed

- The `<timestamp_unix_nano>` field of each FIRE BLOCK line, which becomes the Firehose block
  time, now includes the millisecond remainder that Lorentz and later headers carry in
  `mix_hash` (BEP-520), like go-bsc's `Header.MilliTimestamp()`. Pre-Lorentz blocks keep
  whole seconds. The Ethereum block header's `timestamp` is unchanged.

## v0.1.3-fh3.1

### Changed

- Rebased onto upstream `v0.1.3` (`f0b444f`), the release for the Chapel Jenner hardfork
  (BEP-718) at 2026-10-29 02:30:00 UTC (`1793241000`): BEP-702 CAS20 stateful precompiles,
  BEP-703 Payment Lane, the BEP-706 millisecond timestamp precompile at `0x70`, per-byte pricing
  of the `0x68` double-sign evidence precompile, and BEP-675 BidBlock gRPC and revocation
  changes. Mainnet Jenner is not scheduled. The reth pin moves to `streamingfast/reth`
  `bnb-v0.1.3-fh3.1-1`, which tracks bnb-chain/reth `v0.1.3`.
- `ACTIVATIONS.md` lists each hardfork, its status on mainnet and Chapel, and its effect on the
  Firehose block.

### Fixed

- Payment Lane metadata reads no longer appear in the Firehose block. They run on the traced EVM
  only when the lane cache misses (for example after a restart), so tracing them would have
  added system calls that differ between nodes; geth reads the same values from raw state.
- CAS20 precompile calls now appear in the Firehose block as they do in geth: storage changes
  and logs keep the order the precompile made them in, a slot written twice in one call reports
  its intermediate value, and a reverted call keeps its storage changes, code install and logs.
  The precompiles report each write to `reth_firehose::precompile_effects` as they make it,
  instead of the inspector reading them back from the journal when the call ends.
- A CAS20 storage write that runs out of gas is no longer reported. geth charges a write before
  making it, so a call that runs out of gas on a write never shows that write.
- A system transaction sent as a dynamic-fee transaction with a zero tip and a non-zero fee cap
  is recognized as a system transaction, as the executor does. Firehose traced it as a normal
  transaction and the node panicked on its missing receipt.
- `eth_call`, `eth_estimateGas`, `debug_traceCall` and `eth_simulateV1` with a time or number
  override that crosses a hardfork run under the overridden block's fork again; the Firehose EVM
  config skipped the override rules (streamingfast/reth `bnb-v0.1.3-fh3.1-1`).

## v0.1.2-fh3.1-3

### Changed

- Firehose `Call.keccak_preimages` now keeps only the preimages that explain a storage slot written by the transaction: the hash is the storage key, the storage key is the hash plus a small offset (a struct field or array position), or the hash appears inside another kept preimage (up to 16 levels). Preimages of hashes that never lead to a written storage slot, and preimages over 256 bytes, are no longer recorded (see streamingfast/reth#57).
- Firehose limits the call input and return data a transaction records: past 50 MiB of internal call input or 25 MiB of return data, later calls keep only the 4-byte selector of their input and no return data, and set `Call.input_truncated` / `Call.return_data_truncated`. The root call is never cut, and a block that would still encode to more than 1 GiB has both limits halved until it fits (see streamingfast/reth#57).

## v0.1.2-fh3.1-2

### Changed

- The Docker image contains `firehose-ethereum` `v2.23.0`.

## v0.1.2-fh3.1-1

### Changed

- Bumped `streamingfast/reth` to `bnb-v0.1.2-fh3.1-1`, which stops recording keccak preimages
  larger than 256 bytes. `Call.keccak_preimages` exists so a consumer can walk a storage slot back
  to the expression that produced it, and Solidity's slot derivations are small: 32 bytes for a
  dynamic array or a `bytes`/`string` longer than 31 bytes, 64 bytes for a mapping with a
  value-type key, and 32 bytes plus the key for a `mapping(string => V)`. 256 bytes covers all of
  those, with room for a 224-byte dynamic key. The large ones came from contracts hashing their own
  data and could reach 64 KiB each; they are dropped rather than truncated, since a truncated
  preimage no longer hashes back to its key.

## v0.1.2-fh3.1

### Changed

- Rebased onto upstream `v0.1.2` (`968d07d`), which brings BEP-675 BidBlock (`mev_sendBidBlock`
  and the whole builder-permission path), the Pasteur mainnet schedule and system-contract
  upgrade, the BSC release identity in `--version`, tolerant `BlocksByRange` wire decoding,
  and a batch of RPC parity fixes. The reth pin moves to `streamingfast/reth`
  `bnb-v0.1.2-fh3.1`, which tracks bnb-chain/reth `v0.1.2`.
- Upstream now reports its own out-of-EVM state writes to the state hook so the incremental
  state root sees them: the system-contract upgrades and the Prague `HISTORY_STORAGE_ADDRESS`
  deployment in `executor.rs`, and the `SYSTEM_ADDRESS` sweep plus validator block reward in
  `post_execution.rs`. The Firehose `on_code_change` / `on_balance_change` emissions on those
  same paths are unchanged and sit alongside the new `on_state` calls — the two feed different
  consumers and neither double-counts.

### Fixed

- Bounded the memory the node retains while recovering a fork, backported from upstream
  `develop` ahead of the next upstream release: ancestor recovery now runs at most 3 walks
  concurrently instead of one per announced head, commits the progress it made when a walk
  halts instead of discarding it (bnb-chain/reth-bsc#462), and applies fork choice after every
  accepted payload while releasing each block body as the range is consumed
  (bnb-chain/reth-bsc#501). Before this, an archive node more than 2048 blocks behind
  re-imported the same range 15-20 times and grew the heap ~50 GB/min until it was OOM-killed;
  the reporter of bnb-chain/reth-bsc#500 measured peak heap dropping from 275 GB to 3.1-14.5 GB
  and steady state from 50-260 GB to 2.7 GB over 24 hours, with block hashes still matching
  `bsc-dataseed`. Two problems from that report are *not* addressed here and remain open
  upstream as bnb-chain/reth-bsc#503: the staged pipeline still rolls the canonical head back
  over live-import progress, and live import runs at about 126 blk/min against BSC's ~133, so a
  node that falls deeply behind may still fail to converge.

## v0.1.1-fh3.2

### Fixed

- Stop advertising a finalized block that is not an ancestor of the block being emitted
  (`streamingfast/reth` `bnb-v0.1.1-fh3.2`). Every `FIRE BLOCK` line carried the node's finalized
  head as of the moment the block executed, so blocks from a side branch were published with a LIB
  number from the canonical chain — downstream then marked its own block at that height
  irreversible and saw it replaced by the reorg. Seen on mainnet at 120653740, where a four-block
  branch was published with LIB 120653741, one of them naming a height above the block itself.

## v0.1.1-fh3.1

### Changed

- The reth crates now come from `streamingfast/reth` tag `bnb-v0.1.1-fh3.1` (branch
  `release/bnb-0.x`) instead of the `streamingfast/bnb-reth` branch `firehose/0.1.x-bsc`,
  `testing/bsc-ef-tests` included.

### Fixed

- A node started on an empty chain now emits the genesis block (block 0, with its full alloc) as a
  `FIRE BLOCK` line. The genesis block is written to the database without being executed, so
  Firehose streams used to start at block 1. Block 1 is now traced as a normal block. Ported from
  streamingfast/reth#23 through streamingfast/bnb-reth#2.

## v0.1.1-fh

Release ready for prime time


## v0.1.1-fh-beta-13

### Fixed

- Include the SELFDESTRUCT refund when resolving an account's post-transaction balance
  (`streamingfast/bnb-reth` port of `streamingfast/reth` `v2.3.0-fh-7`). On the truly-destroyed
  path (EIP-6780: contract created in the same transaction, or pre-Cancun) revm credits the
  beneficiary in place and records the move only inside its `AccountDestroyed` journal entry — no
  `BalanceTransfer` is pushed — so the journal walk backing the `RewardTransactionFee` and
  `GasRefund` events missed it. A coinbase or sender that received a suicide refund then reported
  an `old_balance` contradicting the `SuicideRefund` event emitted moments earlier.

## v0.1.1-fh-beta-12

### Fixed

- Restored two beta-4/6 fixes dropped during the v0.1.1 rebase: the EIP-2935
  history-storage system call is captured again (`transact_system_call` routes through the
  inspector when tracing), and the canonical block size again excludes blob sidecars.
  (beta-10/11 traces were missing `system_calls` entirely and misreported `size` on blob
  blocks.)

## v0.1.1-fh-beta-11

### Added

- When the node rejects a block because its system transactions do not match
  (`UnexpectedSystemTx`), it logs the gas used by each transaction it executed (log target
  `bsc::executor::diagnostic`), so the diverging transaction can be found by comparing with the
  canonical receipts.

## v0.1.1-fh-beta-10

### Changed

- Rebased onto upstream `v0.1.1` (`457f81a`): Pasteur mainnet activation scheduled
  (2026-08-25), upstream network/blocks-by-range improvements, and the new
  `bnb-chain/reth` pin (`c13b0986`) which streams finalization-appended (system-tx)
  receipts to the engine receipt-root task. The Firehose fork of the reth crates moved to
  `streamingfast/bnb-reth` branch `firehose/0.1.x-bsc` accordingly, with the same
  finalization-receipt streaming mirrored in the Firehose-traced engine execution path.
- Carries the beta-8 hard funding gate (replay funding never active under the Firehose
  inspector) and the beta-9 fast RocksDB `TransactionHashNumbers` healing.

Note: the block 106696194 pipeline divergence (deposit system tx short by one tx fee) is
NOT known to be fixed by this rebase — it reproduces with tracing disabled and is being
reported upstream.

## v0.1.0-fh-beta-7

### Added

- `FIREHOSE_DISABLED=true` kill-switch: skips tracer initialization entirely, so the node
  executes through the plain untraced path, byte-identical to un-instrumented reth-bsc. The
  firehose ExEx idles in no-op mode (still advancing `FinishedHeight` so the WAL prunes). Ops
  lever for isolating tracing-induced behavior — e.g. the block 106696194 deposit-value
  divergence under investigation.

## v0.1.0-fh-beta-3

### Fixed

- Panic during mainnet sync ("mismatch between call log and receipt log BlockIndex"): system
  transactions bypass the generic wrapper's per-transaction log accounting, so a log-bearing
  system tx (e.g. the validator deposit) left the block-wide log counter behind and the next
  system tx's call logs lagged its receipt logs. The chain executor now reports each system
  tx's committed log count and the inspector folds it into block-wide log indices.

## v0.1.0-fh-beta-2

### Fixed

- Panic during mainnet pipeline sync ("caller expected to be in transaction state"): BSC's
  internal consensus reads (validator-set / turn-length `eth_call`s) run on the same
  inspector-carrying EVM as real transactions and fired tracer hooks between transactions.
  These reads are now executed with Firehose tracing suspended — matching geth, which never
  traces them.

## v0.1.0-fh-beta-1

### Fixed

Parity with the geth-BSC Firehose reference (`streamingfast/go-ethereum`, `release/bnb-1.x-fh3.0`):

- Transaction fee (and EIP-4844 blob fee) balance changes are now credited to the consensus
  `SYSTEM_ADDRESS` (`0xffff…fffe`) instead of the block beneficiary, matching BSC's
  fee routing (`REASON_REWARD_TRANSACTION_FEE` / `REASON_REWARD_BLOB_FEE`).
- Parlia system transactions (deposit, slash, finality reward, validator-set update, genesis
  and Feynman initialization) are now traced as ordinary transaction traces at their actual
  execution point inside the end-of-block finalize step, instead of empty placeholder traces
  during body iteration with the real EVM work mis-attributed to a system-call window.
- The `distribute_incoming` sweep (SYSTEM_ADDRESS → validator, a direct non-EVM state write)
  now emits its two balance changes (`REASON_REWARD_TRANSACTION_FEE`), like geth's
  `BalanceDecrease/IncreaseBSCDistributeReward` hooks.
- System-contract code upgrades and the Prague history-storage deploy (direct non-EVM code
  installs) now emit code changes.

Known divergences from geth, by design or accepted: no gas-change events (dropped in Firehose
Ethereum tracer v5); system-tx sender nonce changes inside the EVM are emitted (geth suppresses
them under its backward-compatibility flag); the pre-Kepler two-step system-reward split emits a
single sweep pair here (modern blocks are identical).

## v0.1.0-fh-beta

### Added

- Firehose instrumentation for BSC: the `reth` crates are consumed from the
  [streamingfast/bnb-reth](https://github.com/streamingfast/bnb-reth) fork (branch
  `firehose/0.x-bsc`), which carries the `reth-firehose` crate and the engine-tree /
  pipeline tracing hooks. The `reth-bsc` binary initializes the process-wide tracer,
  wraps `BscEvmConfig` in `FirehoseEvmConfig` (pipeline path), and installs the
  Firehose ExEx — every validated block is emitted as a `FIRE BLOCK` line on stdout.
- `Dockerfile.sf` / `sf-release.yml`: Docker image build that bundles `fireeth` driving
  `reth-bsc` as its reader node, published to `ghcr.io/streamingfast/reth-bsc`.

### Fixed

- A fresh node (still at genesis) could never peer: the chain-spec `head()` helpers leave
  the head hash at the zero default, eth/69 status advertised that zero hash, and the
  handshake rejects zero blockhashes. The network head now falls back to the genesis hash.
