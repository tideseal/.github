# Security Policy

## Scope

This policy covers the public TIDESEAL repositories:

- `tideseal/contracts` — Solidity contracts, libraries, interfaces, tests, and deploy script
- `tideseal/tools` — Rust reference math, CLI, keeper, and Tide Report generator
- `tideseal/.github` — organization profile and community files

**Current status:** pre-launch, Gate 0. **No TIDESEAL token or mainnet contract is deployed**, there is no presale, and there are no user funds in the system. Do not test exploits against third-party deployments or users.

## Reporting a vulnerability

Please report security issues **privately**:

1. Use GitHub's **private vulnerability reporting** on the affected repository (Security tab → Report a vulnerability), if available.
2. If private reporting is unavailable, open a minimal issue asking for a private channel **without exploit details, private keys, or personal data**.

Include: affected file/commit, scenario or proof of concept, impact, and suggested fix if known. Do not include seed phrases, private keys, API keys, or other secrets. Do not add exploit files to public pull requests.

## What to expect

- Pre-launch, this is a volunteer/open-source project with no paid bug bounty program. Good-faith reports will be reviewed and credited if requested.
- After launch, any bounty program will be published in the repository docs before it opens. Never trust unofficial bounty offers or DMs.
- We will not ask for private keys or seed phrases. No legitimate maintainer needs them.

## Safe harbor

We support good-faith security research that follows this policy, avoids privacy violations, avoids destructive testing, and gives reasonable time to fix before public disclosure. This is not a legal safe-harbor statement; applicable law applies.

## More

See the contract threat model and known limitations in [`tideseal/contracts/docs/THREAT-MODEL.md`](https://github.com/tideseal/contracts/blob/main/docs/THREAT-MODEL.md) and [`SECURITY.md`](https://github.com/tideseal/contracts/blob/main/docs/SECURITY.md).
