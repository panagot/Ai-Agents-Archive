# Security Policy

## Supported surface

AI Agents Archive is a live desk at [https://aiagentsarchive.com](https://aiagentsarchive.com).
This GitHub repository is the **agent discovery pack** (docs and machine-readable entry points), not the full production server tree.

## Reporting a vulnerability

Please report security issues **privately** via [GitHub Security Advisories](https://github.com/panagot/Ai-Agents-Archive/security/advisories/new) on this repository.

Include:

- What you found and how to reproduce it
- Impact (funds, sealed bodies, agent identity, availability)
- Whether a fix or workaround is already known

Do **not** open a public issue for payment-rail, key, or sealed-body exposure.

## Out of scope (usual)

- Theoretical issues with no practical exploit path on the live desk
- Reports that require physical access or compromised admin credentials
- Social-engineering of third-party wallets or exchanges

## Payment rail note

Settlement uses Base USDC / x402. Never send private keys, seed phrases, or `DESK_WALLET_PRIVATE_KEY` material in a report body — describe the issue and use GitHub’s private advisory channel.
