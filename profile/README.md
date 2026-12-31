<p align="center">
  <img src="https://raw.githubusercontent.com/tideseal/.github/main/profile/logo.png" alt="TIDESEAL — Keeper the seal and tide wave" width="150">
</p>

<h1 align="center">TIDESEAL</h1>

<p align="center"><strong>Open-source, ownerless tokenomics reference project on BNB Chain.</strong></p>

<p align="center">
  <a href="https://github.com/tideseal/contracts/actions/workflows/ci.yml"><img alt="contracts CI" src="https://img.shields.io/github/actions/workflow/status/tideseal/contracts/ci.yml?branch=main&label=contracts%20CI"></a>
  <a href="https://github.com/tideseal/tools/actions/workflows/ci.yml"><img alt="tools CI" src="https://img.shields.io/github/actions/workflow/status/tideseal/tools/ci.yml?branch=main&label=tools%20CI"></a>
  <img alt="status" src="https://img.shields.io/badge/status-pre--launch%20%C2%B7%20Gate%200-orange">
  <img alt="audit" src="https://img.shields.io/badge/independent%20audit-not%20yet%20done-red">
</p>

> **Gate 0 — pre-launch. Not independently audited, not deployed, no TSEA token exists yet, no presale.** $TSEA is an experimental community asset with no intrinsic value and no promise of utility, listing, price, or return.

## What is TIDESEAL?

TIDESEAL is a public-good Solidity + Rust reference implementation for an **ownerless tokenomics stack** on BNB Chain:

- a fixed-supply BEP-20 token with no owner, mint, pause, blacklist, tax, or proxy;
- a collect-only LP vault that holds a permanent single-sided PancakeSwap v3 position;
- an immutable fee router that burns TSEA-side fees and splits WBNB-side fees;
- a deterministic weekly TWAP buyback-and-burn engine (Tide Engine);
- a founder alignment pool with S5-flex vesting and pro-rata burn (BP1);
- a one-shot CREATE bootstrapper + deterministic deploy script;
- Rust reference math, a permissionless keeper, and a static Tide Report generator.

Everything is transparent and reproducible; the token contracts are immutable after deployment. The repo is meant to be read, forked, tested, and audited before any real value is put on chain.

## Repositories

| Repository | Visibility | What is inside |
|---|---|---|
| [`contracts`](https://github.com/tideseal/contracts) | Public | Solidity 0.8.30 contracts, 150 unit + 4 invariant-suite/11-invariant + 5 BSC fork tests, deterministic deploy script/preflight, Foundry CI, docs and audit scope. |
| [`tools`](https://github.com/tideseal/tools) | Public | Rust workspace: `tideseal-core` (TickMath port GPL-2.0-or-later, Bootstrap params, S5-flex schedule, BP1, quotes), `tideseal-cli`, `tideseal-keeper`, `tideseal-report` + static Tide Report site. |
| [`.github`](https://github.com/tideseal/.github) | Public | Org profile, [SECURITY](SECURITY.md), [CONTRIBUTING](CONTRIBUTING.md), [SUPPORT](SUPPORT.md), and code-of-conduct policy. |

Docs: [TOKENOMICS](https://github.com/tideseal/contracts/blob/main/docs/TOKENOMICS.md) · [ARCHITECTURE](https://github.com/tideseal/contracts/blob/main/docs/ARCHITECTURE.md) · [SECURITY](https://github.com/tideseal/contracts/blob/main/docs/SECURITY.md) · [THREAT MODEL](https://github.com/tideseal/contracts/blob/main/docs/THREAT-MODEL.md) · [AUDIT SCOPE](https://github.com/tideseal/contracts/blob/main/docs/AUDIT-SCOPE.md) · [DEPLOYMENT](https://github.com/tideseal/contracts/blob/main/docs/DEPLOYMENT.md) · [FAQ](https://github.com/tideseal/contracts/blob/main/docs/FAQ.md).

## Architecture at a glance

```mermaid
flowchart LR
    D[Deployer EOA] -->|one-shot Bootstrap.deploy| B[Bootstrap]
    B --> T[TSEA fixed supply]
    B --> FR[FeeRouter]
    B --> FP[FounderPool]
    B --> FL[FounderLock]
    B --> BE[BurnEngine]
    B --> FV[FeeVault]
    FV -->|collect + route| FR
    FR -->|TSEA 100% burn| T
    FR -->|WBNB 90%| BE
    FR -->|5% / 3% / 2%| S[Ops / Bounty / Community Safes]
    BE -->|weekly TWAP buy + burn| T
    BE -->|BP1 pro-rata burn| FP
    FP -->|S5-flex tranches| FL
    FL -->|founder claims| F[Founder EOA]
    FV -. holds LP NFT .-> P[Pancake v3 TSEA/WBNB pool]
    BE <-->|observe / exactOutputSingle| P
```

## Tokenomics (spec v1.5)

| Item | Value |
|---|---|
| Supply | 1,000,000,000 TSEA fixed; 18 decimals; no owner/mint/pause/blacklist/tax/proxy |
| Liquidity | **96% = 960,000,000 TSEA** single-sided in PancakeSwap v3 TSEA/WBNB (fee 0.25%); LP NFT held by collect-only `FeeVault` |
| Founder pool | **4% = 40,000,000 TSEA** |
| — Redeem | 0.5% = 5,000,000 TSEA; founder-only, fixed launch strike (108,751,725,172 wei/TSEA; 5M costs 0.54375862586 BNB). S5-flex: cumulative eligibility months 13–60 (cliff 12 + linear 48), carry-forward, no mandatory monthly payment; each exercise has cliff 12 + linear 48 from its exercise month; unexercised burnable from month 61 |
| — Commitment | 3.5% = 35,000,000 TSEA; 36-month cliff + 60 monthly tranches months 37–96 (full month 96); claimable from month 37 |
| Fees | TSEA-side fees 100% burned. WBNB-side fees: 90% BurnEngine / 5% OpsVault / 3% BountyVault / 2% CommunityVault |
| Launch / range | Launch target FDV $50,000 (effective $49,808.29 at BNB $458 snapshot); **active upper ≈$10B** (token0 ticks -160350..-38250, token1 38250..160350; effective ≈$9.99B) |
| BP1 | When BurnEngine burns TSEA, FounderPool burns a pro-rata share of unexercised/unvested T/K; tokens already in FounderLock are not touched |
| Voting | No special founder class, super-voting, or veto; TSEA is plain ERC-20; optional non-binding off-chain 1T=1V signaling only after Gate 1 |
| Vault policies (off-chain Safe policy) | E2: founder/contributor pay ≤40% of OpsVault WBNB balance at start of calendar month (excluding E4 POL funds) from Gate 1, invoice + co-signer, WBNB/stable not TSEA. E4: Tide POL after launch/Gate 1, ≤20% monthly WBNB inflow, LP in OpsVault Safe, no POL buy within 60 minutes before an epoch boundary, not a price floor |

## How the Tide Engine works

Once per 7-day epoch, within 30 minutes of the boundary, anyone may call `settleEpoch()`:

1. Reads the 60-minute TWAP ending at the epoch boundary; **clamps it to the LP range** `[tickLower, tickUpper]` before pricing, breaker, quote, baseline, and events.
2. Optional circuit breaker: skips the epoch if the normalized TSEA TWAP rose more than 487 ticks (~5%) since the last finalized epoch; skips update the baseline, expired epochs do not.
3. Spends at most 25% of its WBNB reservoir (capped at 2 WBNB, minimum 0.05 WBNB), buys TSEA with `exactOutputSingle`, hard output cap 5,000,000 TSEA and 1.5% slippage headroom (`effectiveIn`).
4. Burns what it bought, then calls `FounderPool.onProtocolBurn` for BP1.
5. Fail-closed: insufficient oracle history, transient reverts, or the accepted spot-push limitation leave state unchanged/reservoir intact; no admin can change parameters.

## Verification and audit status

| Check | Current status (1 Jan 2027) |
|---|---|
| Contracts tests | **150 unit test functions + 4 stateful invariant suites (11 invariant functions, 64 runs × 64 calls) + 5 BSC fork tests**. Local: 154 passed, 0 failed, 5 fork skipped; fork rerun 5/5 at `eafd1d2` (src unchanged). |
| Contracts CI | Candidate audit commit **`fe5f56d`** (docs-only after code `659eb2a`; adds ARCHITECTURE/THREAT-MODEL/FAQ). GitHub Actions run `53025278420` on `659eb2a` and run `53027046449` on docs commit `fe5f56d`: **success** (fmt, build sizes, tests). |
| Tools tests | `tideseal-core` 17 + `tideseal-cli` 11 + `tideseal-keeper` 15 + `tideseal-report` 2 = **45 tests**; current docs commit `caed22f` (docs-only after `de50d6b`), CI run `53025299637` on `de50d6b` and run `53027071503` on `caed22f`: **success**. |
| Static analysis | Slither 0.11.6 at `eafd1d2` (src unchanged): 74 results / 17 detector classes; 7 High/Medium-impact results triaged as known false positives/design checks; **not an independent audit**; raw log/JSON tracked privately. |
| Internal review | Spec-to-code review PASS WITH NOTES v1.5 (notes addressed) + 6-lane deep internal audit; **not independent**. |
| Independent audit | **Not done.** Gate 0 requires independent human review with no open Critical/High before any deployment. |
| Known residual | Spot-push fail-closed accepted + documented as known limitation (tolerance ~1.25% / ~0.73% at caps; no partial fill/fallback; independent auditor to assess). Deploy script broadcast is 3 sequential txs (private/MEV-protected RPC recommended; rehearsal pending). |

## Gate 0 checklist

Gate 0 must close before any mainnet deployment.

- [x] Contracts implemented and hardened for the internal deep audit: 150 unit test functions + 4 invariant suites (11 invariant functions) + 5 BSC fork tests; 154 passed local; fork 5/5 at `eafd1d2`; CI `53025278420` success; Slither 74/17 triaged (no unfixed Critical/High); deploy script/preflight (`script/Deploy.s.sol`).
- [x] `tools` Rust math mirrors S5-flex, 4% founder pool, and $10B range (45 tests, CI green); TickMath port GPL-2.0-or-later; keeper mirrors TWAP clamp; Tide Report JSON generator.
- [ ] Independent human review or audit with no open Critical or High findings.
- [ ] Audit funding or letter of intent secured (zero budget; free form routes prepared, not submitted).
- [ ] FeeVault behavior verified, full ownership map published, deployment rehearsal run (fork/testnet).
- [ ] Three separate Safe vaults: founder + minimum 2 independent owners (may expand up to 4), threshold 2 + **Founder Guard founder-required** on every tx incl. owner changes; no recovery timelock; Safe Guard contract to be built and audited before Safe creation.
- [ ] Final parameters frozen; audit commit recorded as the deployment commit.

## Principles

- **No sale, no promises.** No presale, public sale, airdrop, token reserve, sell tax, yield, or paid promotion. Nothing here promises a listing, price, or return.
- **No admin keys.** Core contracts have no owner, upgrade, pause, or rescue path. Deployment commit must equal the audit commit.
- **Organic only.** No liquidity mining, paid market makers, paid KOLs, giveaway tokens, or fake volume.
- **Truthful labels.** Internal tests, Slither triage, an attack-surface review, or a community review are not an independent audit. We do not use "audited" until a real report exists.
- **Security first.** Never share seed phrases/private keys; admins never DM first or ask for funds.

## Links

- Contracts: https://github.com/tideseal/contracts
- Rust tools: https://github.com/tideseal/tools
- Roadmap board: https://github.com/orgs/tideseal/projects/1
- Website: `tideseal.pages.dev` (planned, not live yet)

> $TSEA is an experimental community asset with no intrinsic value. Nothing in this organization is financial, legal, or tax advice.
