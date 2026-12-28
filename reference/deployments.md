# Staging deployments

Use these endpoints and contracts for staging competition. All deployments use mainnet chains.

## Ethereum Mainnet (staging)

Contracts deployed and verified on-chain; service-side config still has open decisions (marked TODO below) before `mainnet-staging` can be added to `deploy.json` on `main`.

| Name | Value |
|------|-------|
| Orderbook API | `https://barn.api.cow.fi/mainnet` |
| CoW Explorer | `https://dev.explorer.cow.fi/` (mainnet is the default chain, no suffix) |
| CoW Frontend | `https://dev.swap.cow.fi/` |
| BYOS endpoint | `https://byos-mainnet-staging.bleu.builders` (not yet provisioned) |
| Escrow address | `0xc3adE6d5703bB06C58258acC4318EDB3cc37aD35` |
| Trampoline Factory address | `0x112218C99DBd4a9363b68CC396Ef4A3b7b138FD1` |
| Admin (multisig) | `0x25b546419Fb7f547b2C04Fb421608a83899CF285` (shared with bnb/avax/base-prod) |
| Operator | `0x8d8cB128D7e61e857cB4E142Bc074aa8283eBbFd` (shared with bnb/avax/base-prod; funded 0.005 ETH on mainnet) |
| Submitter | `0xbcc76Dc188cF4FF188D0B9de679EBBB8EB855f1b` (mainnet-specific; **not yet bonded with CoW — cannot settle until it is**) |
| `transferCooldownPeriod` | 3600s |
| `cooldownPeriod` | 259200s |
| Max `validUntil` | 5 minutes — mirrors bnb/avax; purely a timing margin, not value-denominated, so no chain-specific reason to diverge (mainnet's slower ~12s block time argues against going shorter, if anything). |
| `MIN_COLLATERAL` | `13200000000000000` wei (0.0132 ETH) — sized to CIP-87's ~$20 USD bound at ETH/USD ≈ $1,521.27 (two independent reads, 2026-12-22). Re-check against spot price before deploying if this sits for a while. |
| `MAX_PROPOSAL_SLIPPAGE_BPS` / `_NATIVE` | `0` / `0` — not a tunable decision: ADR-0019's v1 configuration restriction requires both to be zero at startup (nonzero is a config error). Re-enabling non-zero slippage requires a new collateral exposure review first. |
| `DEFAULT_GAS_PRICE` | `5000000000` wei (5 gwei) — mainnet base fee was ≈0.067 gwei at decision time (2026-12-22, two independent RPC reads via publicnode.com); set with ~75x headroom over spot as a fallback, not tracking live conditions. |

Still open on the infra side (see `deploy.json` / `docs/deploy.md` for the port-allocation and env-file mechanics): the exact host port block (guessed as `65432/66379/69585/69586/63001` for postgres/redis/byos-public/byos-internal/admin — unverified, run `pnpm check-ports` against the live deploy host once `env/mainnet-staging/` exists there), and `env/mainnet-staging/.env{,.byos,.admin}` themselves, which live only on the deploy host (pulled/pushed via `pnpm pull-secrets`/`push-secrets`) and are not part of this repo.

**Do not merge the `mainnet-staging` entry in `deploy.json` to `main` until `env/mainnet-staging/` is fully populated and verified on the deploy host.** `scripts/deployment/server.py`'s `deploy()` resolves every project declared in `deploy.json` up front, unconditionally, before filtering down to whatever project was actually targeted — so one incomplete project in the manifest breaks `pnpm deploy` for every environment (bnb/avax/base included), not just the new one.

## BNB Chain (staging)

| Name | Value |
|------|-------|
| Orderbook API | `https://barn.api.cow.fi/bnb` |
| CoW Explorer | `https://dev.explorer.cow.fi/` |
| CoW Frontend | `https://dev.swap.cow.fi/` |
| BYOS endpoint | `https://byos-bnb-staging.bleu.builders` |
| Escrow address | `0x30729320BD36E6F0FD117A956921f6Fc3F34333A` |
| Trampoline Factory address | `0x934b5d82f45F154936E3f9e0aBc803d2fa4ad49c` |
| Max `validUntil` | 5 minutes ahead |
| Min collateral | 0.0001 BNB |
| `MAX_PROPOSAL_SLIPPAGE_BPS` | 10 bps |
| `MAX_PROPOSAL_SLIPPAGE_NATIVE` | 1 BNB |

## Avalanche C-Chain (staging)

| Name | Value |
|------|-------|
| Orderbook API | `https://barn.api.cow.fi/avalanche` |
| CoW Explorer | `https://dev.explorer.cow.fi/avax` |
| CoW Frontend | `https://dev.swap.cow.fi/` |
| BYOS endpoint | `https://byos-avax-staging.bleu.builders` |
| Escrow address | `0x37e40b75405D5A21aa0133FB16e57c66aBb89D05` |
| Trampoline Factory address | `0xca4626FbdA6236F670d3167b98eeFa5C4e7fb1b6` |
| Max `validUntil` | 5 minutes ahead |
| Min collateral | 0.05 AVAX |
| `MAX_PROPOSAL_SLIPPAGE_BPS` | 10 bps |
| `MAX_PROPOSAL_SLIPPAGE_NATIVE` | 1 AVAX |
