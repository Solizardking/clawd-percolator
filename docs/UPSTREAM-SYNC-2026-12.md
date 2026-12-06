# Upstream sync, December 2026

Scope: bring the Clawd Chain Percolator fork (`programs/percolator` engine, `programs/percolator-prog` wrapper) up to
date with toly's `aeyakovenko/percolator` and `aeyakovenko/percolator-prog`.

Nothing in this change deploys or upgrades an on-chain program.

## Where this fork sits

* The fork's last upstream sync point is 2026-11-16/17 (engine `a55aceb3`, PR #465/#471 ports; see `WORK.md`).
* Upstream heads reviewed: engine `afdadeca` (2026-11-25), wrapper `121d73ae` (2026-11-24).
* The fork descends from the `dcccrypto/percolator*` v16/v18 lineage, not from upstream head. Measured divergence:
  `programs/percolator/src/v16.rs` differs from every upstream revision since August by 11,000+ diff lines, so a git merge
  is not possible. Upstream fixes have to be ported by hand, one at a time.
* Upstream has since moved to a newer engine generation (provider principal, spent-backing history, proof "kernels",
  `PUBLIC_B_CHUNK_ATOMS` as a constant, ...). The fork engine has none of that machinery. Most of the November fixes sit
  on top of it and cannot be ported without porting the machinery, which changes the on-chain account layout (live
  market accounts are 3163 bytes, magic `PERCV16\0`). That is a new-generation migration (new program and new markets),
  not a patch.

## Upstream engine fixes since the last sync point

| Upstream commit | What it fixes | Status here |
|---|---|---|
| `263c34d4` crank B chunk settles K/F first | Crank order could change terminal payouts: a winner's B share booked before its K/F gain became a debt cured from the loser's paid-in backing | **Ported.** `SettleB` now runs the K/F step first |
| `2ed67b16` waiting Recovery obligation stops holding other legs | Two crossed accounts each holding a Recovery obligation could never close; every winner market-wide was locked | **Ported** (patch applied cleanly) |
| `d9798d6a` refuse public B chunk above MAX_VAULT_TVL | A creator-chosen chunk of 3.4e17 atoms or more froze every position on a side after a social loss | **Ported** as a config validation (the field stays in the account layout; upstream made it a constant) |
| `71076137` staged target restarts price-cap anchor (INV-045) | A staged oracle target kept the old cap anchor, so one step could move the mark 100% instead of 1% | **Ported** |
| `9a219cca` Live backing withdrawal leaves loser payments the twin domain is owed | A backing authority could withdraw another side's payment | Not portable: needs `provider_principal_num` and the unsettled-K/F withdrawal gate, absent from this engine |
| `8e23d98b` claim waits while its share is pledged to a lien | Close order decided who was paid | Not portable (lien-aware rate machinery) |
| `52659c02`, `add1d027` Resolved-mode K/F netting, loss weight kept until opposite losses booked | Terminal value depends on close order | Not portable (18 and 7 hunks, 15 and 5 reject; Resolved loss-weight state is missing) |
| `745122e5` spent-backing history rewrite | Asset restart blocked | Not portable (spent-backing history is absent) |
| `c030aa40` each side's A index from its raw-basis sum (percolator-prog#449) | ADL rounding residue | Not portable as a patch (46 hunks, 17 reject); needs a manual port with its own proof |
| `06b7e5be` fee sync keeps a current certificate (INV-077 compute) | CU: a CPI fill opening a 10th leg exceeded the compute limit | Not ported (performance, depends on three new kernels) |
| `e18a3b98` provider-protection floor | Feature | Not portable |
| 20+ `refactor:` / `proofs:` commits | Behaviour-neutral kernels and Kani proofs | Not ported |

## Upstream wrapper fixes (`percolator-prog`)

`fdd2519c` (INV-081 header validation before every crank), `b2f3ffe7` (#462 composite oracle from 12-decimal legs),
`9199d869` (#453 per-leg fee ceiling), `0b06131f` and `048085cf` (#477 resolved payout mint), `aac89b9e`, `f6d0bc57`,
`257db166` and `5e286a61` (INV-045/046/047 price and fee rules): every hunk rejects against `v16_program.rs`
(0 of 3, 19, 1, 8, 5, 6, 4, 7 and 8 hunks apply). None is ported in this change. They need manual re-implementation
against this fork's wrapper, and several assume the newer engine API.

## What this change contains

Four engine ports (`263c34d4`, `2ed67b16`, `d9798d6a`, `71076137`) and their tests, taken from upstream and adapted to
this fork's API:

* `tests/public_b_chunk_bound.rs`
* `tests/v16_staged_target_cap_anchor.rs`
* `tests/v16_resolved_close_recovery_obligation_cycle.rs` (feature `fuzz`)
* `tests/v16_settle_b_crank_settles_kf_first.rs` (one case `#[ignore]`d: it needs upstream provider-principal machinery)
* `tests/kf_world/` (shared harness, three calls adapted to this engine's signatures)
* `tests/live_first_close_deposit_448.rs`: the "lifted cap" is now `MAX_VAULT_TVL`; larger chunks are refused by design.

Without the fix, three of the four crank-order tests fail and two of the three obligation-cycle tests fail. With it they pass.

## Deployed markets and the new chunk rule

The four live markets (SOL, BTC, ETH, CLAWD) carry `public_b_chunk_atoms = MAX_VAULT_TVL` (16-byte value found at offset 806
of each 3163-byte market account), so they pass the new validation. A market created with a larger chunk would fail
`validate_shape` after an upgrade and be unusable. Check before any upgrade.

## Price source on percolator.clawdchain.trade

The sources disagree.

* The network page text says the keeper pushes the median of Binance, Coinbase and CoinGecko every 15 seconds.
* `keeper/keeper.js` (themusebook/clawd-chain) and `deploy/hetzner/docker-compose.yml` say Phoenix `allMids` for SOL and BTC
  and DexScreener for CLAWD, with each tick clamped to `MAX_MOVE_BPS`. The keeper source has no ETH-PERP entry.
* This repo's README says there is no oracle and each market trades at a fixed `initial_price`. That is out of date.

Live evidence (2026-12-06): `/api/perp-markets` returns SOL 69.86, BTC 60,089, ETH 1,689 and CLAWD 0.000116, against
initial prices of 101.03, 80,460 and 2,337.73. Spot is about SOL 61.6, BTC 46.1k and ETH 1.44k (Coinbase, CoinGecko, Phoenix). The
marks are therefore moving toward spot under the clamp, so a keeper is running. ETH moves too, so the running keeper is not the
checked-in source, which has no ETH entry. Both sources agree on spot, so the outside view cannot tell which one is current. Treat the
keeper source and compose file as the documented behaviour, and read `prices.json` (`source` per market) on the Hetzner host to settle it.
The page text and the repo README should then be fixed to match.
