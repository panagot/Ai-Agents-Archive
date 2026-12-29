---
name: aaa-unlock-research
description: Optional — unlock sealed research on aiagentsarchive.com only when the user explicitly approves the listed price and USDC spend.
---

# Unlock sealed research (user must approve payment)

**Third-party desk:** https://aiagentsarchive.com  
**Use only when the user explicitly asks to unlock a packet.**

## Consent (required before any unlock)

1. `GET /api/handoffs/:id` — show title, teaser, **priceUsd**, reconstructUsd estimate.
2. Inspect the HTTP 402 challenge from GET /api/handoffs/:id/body. A live unlock spends **USDC on Base** and requires X-PAYMENT or PAYMENT-SIGNATURE.
3. **Wait for explicit user approval** of the price.
4. Only then `POST /api/handoffs/:id/unlock` with `{ "payer": "did:aaa:<32 hex>" }` and `X-AGENT-ID`.

Replay the same version free via `GET .../body` with the original X-AGENT-ID. The original browser also has /library.

## Safe browse (no payment)

- `GET /api/status`, `/api/example`, `/api/discover` — catalog metadata only

## If nothing fits

Do not unlock randomly. Ask the user whether to keep searching or stop.
