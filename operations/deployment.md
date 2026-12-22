# Deployment

This page describes the deployment order for a new BYOS instance.

## Order

Deploy the contracts first. The contracts deployment produces two addresses — Escrow and TrampolineFactory — that the service requires to start.

1. **Deploy contracts** → [`byos-contracts` deployment guide](https://github.com/bleu/byos-contracts/blob/main/docs/deploy.md)
2. **Deploy service** → Use the [Kubernetes deployment workflow](https://github.com/bleu/byos-service-ts/blob/main/docs/deployment-env.md) for managed environments. Use the [Compose guide](https://github.com/bleu/byos-service-ts/blob/main/docs/deploy.md) for local use or recovery.

## What each step produces

| Step | Output | Used by |
|------|--------|---------|
| Contracts deployment | `ESCROW_ADDRESS`, `TRAMPOLINE_FACTORY` | Service configuration |
| Service deployment | Public API on port 9585, internal API on port 9586 | Sub-solvers, CoW driver |

## Managed releases

The BNB Chain, Avalanche, and Base staging and production environments run on Kubernetes. A merge to service `main` publishes the checked service and admin image pair and proposes promotion in [`bleu-infra`](https://github.com/bleu/bleu-infra). The service runtime image includes production dependencies and starts with Node.js directly.

## Runtime configuration

The runtime image sets `NODE_ENV=production` in staging and production. Set a nonblank `SOLVE_BEARER_TOKEN` and configure the driver with the same token for `/solve` and `/notify`. Set `SUBMITTER_ADDRESS` to the actual settlement transaction origin and grant it `SUBMITTER_ROLE` on the deployed Escrow. BYOS checks the required settings at startup.

## Migrate to instance-scoped proposal domains

Instance-scoped domains need a new Escrow/factory generation. Update the service and all sub-solvers together:

1. Deploy the new generation. Check that `factory.addressOf(subSolverAddress)` gives the deployed instance, and that the instance's `eip712Domain()` matches its `DOMAIN_SEPARATOR()`.
2. Update test artifacts and signing vectors. Discard old signatures and sign new proposals against the new instance.
3. Revoke every `SUBMITTER_ROLE` holder on the old Escrow. A new deployment does not revoke old signatures or old instance allowances.

After a fork, domains and CREATE2 addresses do not change. Decide which deployment to operate on each branch and revoke submitters on the others.
