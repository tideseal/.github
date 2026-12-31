<p align="center">
  <img src="https://raw.githubusercontent.com/tideseal/.github/main/profile/logo.png" alt="TIDESEAL — Keeper the seal and tide wave" width="150">
</p>

# TIDESEAL

TIDESEAL ($TSEA) is a fixed-supply BEP-20 token on BNB Chain. It has one PancakeSwap v3 pool, a deterministic weekly buyback-and-burn engine that anyone can trigger, and no admin keys in the token or engine contracts.

**Status: Gate 0 — build and audit preparation. Not audited, not deployed, no TSEA token exists yet, and there is no presale.**

## Repositories

| Repository | Visibility | What is inside |
|---|---|---|
| [`contracts`](https://github.com/tideseal/contracts) | Public | Solidity 0.8.30 contracts: TSEA, FeeVault, FeeRouter, FounderPool, FounderLock, BurnEngine, Bootstrap one-shot deployer, BurnEngineDeployer, and TickMath. Foundry tests, CI, and the audit scope. |
| [`tools`](https://github.com/tideseal/tools) | Public | Rust workspace for off-chain work: `tideseal-core` (TickMath port, Bootstrap parameter generator, founder schedule, BP1 math, BurnEngine quotes), `tideseal-cli`, `tideseal-keeper` (oracle growth and settlement), and `tideseal-report` (Tide Report JSON). |

Documentation lives in [`contracts/docs`](https://github.com/tideseal/contracts/tree/main/docs): [TOKENOMICS](https://github.com/tideseal/contracts/blob/main/docs/TOKENOMICS.md), [SECURITY](https://github.com/tideseal/contracts/blob/main/docs/SECURITY.md), [AUDIT-SCOPE](https://github.com/tideseal/contracts/blob/main/docs/AUDIT-SCOPE.md), and [DEPLOYMENT](https://github.com/tideseal/contracts/blob/main/docs/DEPLOYMENT.md).

## How the token is set up

TSEA has a fixed supply of 1,000,000,000 tokens. There is no owner, mint, pause, blacklist, tax, or proxy in the token contract.

970,000,000 TSEA (97%) is minted single-sided into a PancakeSwap v3 TSEA/WBNB pool at the 0.25% fee tier. The LP NFT belongs to `FeeVault`, a collect-only contract, so the position cannot be withdrawn.

The remaining 30,000,000 TSEA (3%) sits in FounderPool as two buckets: 10,000,000 Redeem (founder-only, fixed BNB strike, cliff 12 + linear 60 months) and 20,000,000 Commitment (vests monthly, claimable from month 36). Both buckets shrink pro-rata each time the buyback engine burns TSEA. This is the only non-liquidity allocation.

Fees collected in TSEA are burned in full. WBNB fees split 90% to BurnEngine, 5% to operations, 3% to bounties, and 2% to community.

BurnEngine is the Tide Engine. Once per 7-day epoch, within 30 minutes of the boundary, anyone may call `settleEpoch()`. It reads a 60-minute TWAP ending at the boundary, spends at most 25% of its WBNB reservoir (capped at 2 WBNB, minimum 0.05 WBNB), buys TSEA with a hard output cap of 5,000,000 TSEA and a 1.5% slippage headroom, burns what it bought, and calls FounderPool to burn its pro-rata share. A circuit breaker skips the protocol's buyback for that epoch if the TWAP rose more than 487 ticks (about 5%) since the last finalized epoch; it does not restrict anyone's trading. There is no owner, keeper privilege, VRF, or upgrade.

The planned starting FDV is $50,000 at a recorded BNB/USD snapshot (example with BNB at $458: $49,808.29 effective after tick alignment), with the LP range capped at FDV $250,000,000. Founder and contributor pay comes from OpsVault from Gate 1 (capped at 40%, invoiced, co-signed, paid in WBNB or stablecoins). A Tide POL program through the OpsVault Safe can start once the OpsVault holds at least 0.05 WBNB or at Gate 1, whichever comes first, using up to 20% of monthly WBNB inflow with the LP NFT held by the Safe. Details are in the contracts docs.

TSEA is a meme coin with no intrinsic value and no expectation of financial return. Nothing here promises a listing, a price, or a return.

## Gate 0 checklist

Gate 0 must close before any mainnet deployment.

- [x] Contracts implemented with Foundry tests: 52 unit tests, 3 stateful invariant suites (7 invariant functions across FeeRouter, FounderPool/FounderLock, and BurnEngine), and 5 BSC fork tests (one-shot Bootstrap, chunked oracle growth, fee flow + settlement + BP1, below-minSpend retry, circuit-breaker skip). Slither 0.11.6 at commit `a981508` reports no Critical or High findings.
- [x] `tools` Rust math matches contract outputs for ticks, Bootstrap parameters, BP1, and BurnEngine quotes; `tideseal-keeper` handles chunked oracle growth and settlement, and `tideseal-report` builds Tide Report JSON. Open item: the founder-schedule helpers in `tideseal-core` still use the pre-v1.4 48/24-month locks (see the tools README).
- [ ] Independent human review or audit with no open Critical or High findings.
- [ ] Audit funding or letter of intent secured.
- [ ] FeeVault behavior verified, full ownership map published, deployment simulation run.
- [ ] Three separate 2-of-3 Safe multisigs (founder plus two independent signers each) announced before deployment.
- [ ] Final parameters frozen; audit commit recorded as the deployment commit.

Progress and open work are tracked on the [TIDESEAL Roadmap](https://github.com/orgs/tideseal/projects/1) board.

## Links

- Contracts: https://github.com/tideseal/contracts
- Rust tools: https://github.com/tideseal/tools
- Roadmap board: https://github.com/orgs/tideseal/projects/1
- Website: `tideseal.pages.dev` (planned, not live yet)
