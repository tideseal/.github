# Contributing to TIDESEAL

Thanks for helping improve an open-source, ownerless tokenomics reference project.

**Current stage:** Gate 0, pre-launch. The core contracts are not independently audited or deployed; changes to contracts, tokenomics, or deploy parameters require extra review before audit freeze.

## Where to contribute

- **Contracts:** tests, invariants, documentation, gas/readability improvements that do not change intended behavior.
- **Tools:** Rust reference math, CLI, keeper robustness, Tide Report generator/site.
- **Docs:** architecture, threat model, FAQ, deployment runbook, translations (English-first).
- **Research:** security analysis, economic review, integrations, non-promotional education.

No token sale, presale, airdrop, paid promotion, or price/listing promises are accepted as contributions.

## Workflow

1. Open an issue first for non-trivial changes (bug, design, or test gap).
2. Fork the affected repository and create a focused branch.
3. Keep one change per pull request; include tests or docs where relevant.
4. Run the checks before opening the PR:
   - contracts: `forge fmt --check`, `forge test`, `forge build --sizes`
   - tools: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` (when toolchain is available)
5. Explain what changed, why, and what you verified. Do not claim "audited" or "deployed" without evidence.

## Security issues

Do **not** open public issues or PRs with exploit details. Follow [`SECURITY.md`](SECURITY.md).

## Licensing and attribution

- Contracts: MIT, except the TickMath port which is GPL-2.0-or-later as marked in source.
- Tools: workspace source MIT unless a crate/file states otherwise; `tideseal-core` is GPL-2.0-or-later because it contains the TickMath port (see its README/LICENSE).
- By contributing, you agree your contribution is provided under the applicable repository license. No CLA is required.
- Credit is given in commit history / release notes unless you prefer otherwise.

## Conduct

Be technical, honest, and respectful. See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md). Never share private keys, seed phrases, personal KYC documents, or other people's data.
