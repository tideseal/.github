<p align="center">
  <img src="https://raw.githubusercontent.com/tideseal/.github/main/profile/logo.png" alt="TIDESEAL — Keeper the seal and tide wave" width="150">
</p>

# TIDESEAL

TIDESEAL ($TSEA) is an open-source, ownerless tokenomics reference project on BNB Chain: a fixed-supply BEP-20 token with one PancakeSwap v3 pool, a deterministic weekly buyback-and-burn engine that anyone can trigger, and no admin keys in the token or engine contracts. $TSEA is an experimental community asset with no promised utility or financial return.

**Status: Gate 0 — build, audit preparation, and tokenomics update (S5-flex, 4% founder pool). Not independently audited, not deployed, no TSEA token exists yet, and there is no presale.**

## Repositories

| Repository | Visibility | What is inside |
|---|---|---|
| [`contracts`](https://github.com/tideseal/contracts) | Public | Solidity 0.8.30 contracts: TSEA, FeeVault, FeeRouter, FounderPool, FounderLock, BurnEngine, Bootstrap one-shot deployer, BurnEngineDeployer, and TickMath. Foundry tests, CI, and the audit scope. |
| [`tools`](https://github.com/tideseal/tools) | Public | Rust workspace for off-chain work: `tideseal-core` (TickMath port GPL-2.0-or-later, Bootstrap parameter generator, S5-flex founder schedule, BP1 math, BurnEngine quotes), `tideseal-cli`, `tideseal-keeper` (oracle growth and settlement), and `tideseal-report` (Tide Report JSON). |

Documentation lives in [`contracts/docs`](https://github.com/tideseal/contracts/tree/main/docs): [TOKENOMICS](https://github.com/tideseal/contracts/blob/main/docs/TOKENOMICS.md), [SECURITY](https://github.com/tideseal/contracts/blob/main/docs/SECURITY.md), [AUDIT-SCOPE](https://github.com/tideseal/contracts/blob/main/docs/AUDIT-SCOPE.md), and [DEPLOYMENT](https://github.com/tideseal/contracts/blob/main/docs/DEPLOYMENT.md).

## How the token is set up

TSEA has a fixed supply of 1,000,000,000 tokens. There is no owner, mint, pause, blacklist, tax, proxy, or voting class in the token contract.

960,000,000 TSEA (96%) is minted single-sided into a PancakeSwap v3 TSEA/WBNB pool at the 0.25% fee tier. The LP NFT belongs to `FeeVault`, a collect-only contract, so the position cannot be withdrawn.

The remaining 40,000,000 TSEA (4%) is the founder pool in `FounderPool`:

- **Redeem — 5,000,000 TSEA (0.5%):** founder-only, paid at the fixed launch strike (108,751,725,172 wei per TSEA; 5M costs 0.54375862586 BNB). Under S5-flex, cumulative eligibility grows linearly from month 13 to month 60 (cliff 12 + 48 months), unused eligibility carries forward, and there is no mandatory monthly payment. Each exercise creates a tranche with a 12-month cliff + 48-month linear vesting from its exercise month; tokens never exercised are burnable from month 61. If the founder exercises last at month 60, that tranche fully vests at month 120.
- **Commitment — 35,000,000 TSEA (3.5%):** 36-month cliff, then 60 monthly tranches at months 37–96; claimable from month 37, fully vested at month 96.

Both buckets shrink pro-rata each time the buyback engine burns TSEA (BP1); tokens already moved to FounderLock are not touched. This is the only non-liquidity allocation. There is no reserve, airdrop, presale, or team vesting outside these buckets.

Fees collected in TSEA are burned in full. WBNB fees split 90% to BurnEngine, 5% to operations, 3% to bounties, and 2% to community.

BurnEngine is the Tide Engine. Once per 7-day epoch, within 30 minutes of the boundary, anyone may call `settleEpoch()`. It reads a 60-minute TWAP ending at the boundary, clamps the read to the LP range before pricing (hardening against zero-input boundary skew), spends at most 25% of its WBNB reservoir (capped at 2 WBNB, minimum 0.05 WBNB), buys TSEA with a hard output cap of 5,000,000 TSEA and a 1.5% slippage headroom, burns what it bought, and calls FounderPool to burn its pro-rata share. A circuit breaker skips the protocol's buyback for that epoch if the TWAP rose more than 487 ticks (about 5%) since the last finalized epoch; it does not restrict anyone's trading. There is no owner, keeper privilege, VRF, or upgrade.

The planned starting FDV is $50,000 at a recorded BNB/USD snapshot (example with BNB at $458: $49,808.29 effective after tick alignment). The LP range is active at **≈$10B upper FDV** (approved 1 Jan 2027; token0 ticks -160350..-38250, token1 38250..160350; effective upper ≈$9.99B; max WBNB at top ≈46,767 / ≈$21.4M). Founder and contributor pay comes from OpsVault from Gate 1: at most 40% of the OpsVault WBNB balance at the start of a calendar month (excluding E4 POL funds), invoiced, co-signed, and paid in WBNB or stablecoins. A Tide POL program through the OpsVault Safe runs after launch/Gate 1, using up to 20% of monthly WBNB inflow with the LP NFT held by the Safe; it does not buy within 60 minutes before an epoch boundary and is not a price floor. Details are in the contracts docs.

TSEA is an experimental community asset with no intrinsic value and no expectation of financial return. Nothing here promises a listing, a price, or a return.

## Gate 0 checklist

Gate 0 must close before any mainnet deployment.

- [x] Contracts implemented and hardened for the internal deep audit at `659eb2a` (round-2 deploy-verify fix): 150 unit test functions + 4 stateful invariant suites (11 invariant functions: FeeRouter, FounderPool/FounderLock, BurnEngine, Bootstrap; 64 runs × 64 calls each) + 5 BSC fork tests passing (fork rerun 5/5 at `eafd1d2`, src unchanged; active $10B range). Local `forge test`: 154 passed, 0 failed, 5 skipped. CI run `53018671152` success on `eafd1d2`; run `53025278420` on `659eb2a` success. Deploy script/preflight added (`script/Deploy.s.sol`). Slither 0.11.6 at `eafd1d2` (src unchanged): 74 results / 17 detector classes; 7 High/Medium-impact items triaged as known false positives/design checks, none unfixed Critical/High; raw log/JSON tracked privately.
- [x] `tools` Rust math mirrors S5-flex, the 4% founder pool, and the $10B range at `de50d6b` (comment-only after `531fed9`; CI `53018112802` green: 17 core + 11 CLI + 15 keeper + 2 report = 45 tests; new CI run `53025299637` success); TickMath port is GPL-2.0-or-later; keeper mirrors TWAP clamp; `tideseal-report` builds Tide Report JSON.
- [ ] Independent human review or audit with no open Critical or High findings.
- [ ] Audit funding or letter of intent secured.
- [ ] FeeVault behavior verified, full ownership map published, deployment rehearsal run.
- [ ] Three separate Safe multisigs (founder + minimum 2 independent owners, may expand up to 4 independent owners; threshold 2 + founder-required Safe Guard; no recovery timelock) announced before deployment; Safe Guard contract to be built and audited first.
- [ ] Final parameters frozen; audit commit recorded as the deployment commit.

Progress and open work are tracked on the [TIDESEAL Roadmap](https://github.com/orgs/tideseal/projects/1) board.

## Links

- Contracts: https://github.com/tideseal/contracts
- Rust tools: https://github.com/tideseal/tools
- Roadmap board: https://github.com/orgs/tideseal/projects/1
- Website: `tideseal.pages.dev` (planned, not live yet)
