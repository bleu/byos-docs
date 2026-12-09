# Deployment

This page describes the deployment order for a new BYOS instance.

## Order

Deploy the contracts first. The contracts deployment produces two addresses — Escrow and TrampolineFactory — that the service requires to start.

1. **Deploy contracts** → [`byos-contracts` deployment guide](https://github.com/bleu/byos-contracts/blob/main/docs/deploy.md)
2. **Deploy service** → [`byos-service-ts` deployment guide](https://github.com/bleu/byos-service-ts/blob/main/docs/deploy.md)

## What each step produces

| Step | Output | Used by |
|------|--------|---------|
| Contracts deployment | `ESCROW_ADDRESS`, `TRAMPOLINE_FACTORY` | Service configuration |
| Service deployment | Public API on port 9585, internal API on port 9586 | Sub-solvers, CoW driver |

## Migrate to instance-scoped proposal domains

The audit L1 remediation changes immutable contract bytecode and proposal domains. Deploy a new Escrow/factory generation and update the service and all sub-solvers together. Verify `factory.addressOf(subSolverAddress)` matches the intended deployed instance. Read `eip712Domain()` from the factory for API read/cancellation authentication and from the instance for proposal signing; compare the latter with `DOMAIN_SEPARATOR()`. Both report the factory's deployment-time chain ID. The factory has no domain hash getter.

Require `subSolverAddress` on every proposal POST, including EOAs. Discard signatures created for the factory domain or an old instance and sign fresh proposals against the new instance. Update simulation/on-chain test artifacts and contract-derived signing vectors at the same time. Retiring the old generation requires revoking every `SUBMITTER_ROLE` holder on its Escrow; a replacement deployment alone does not revoke old signatures or remove old inventory allowances. Review and revoke old allowances during migration.

After a chain-ID change, domains and CREATE2 addresses stay frozen. An unused, unexpired proposal may remain executable on both fork branches. Decide which deployment to operate on each branch and revoke submitters on generations being retired.
