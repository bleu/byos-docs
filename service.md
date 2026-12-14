# Service architecture

The off-chain component of BYOS: a single-process service that ingests sub-solver proposals, validates them against the chain, scores them, and answers the CoW driver's `/solve` endpoint with candidate solutions.

Two implementations exist — a [Rust service](https://github.com/bleu/byos-service) and a [TypeScript migration](https://github.com/bleu/byos-service-ts). This page describes the shared architecture; implementation-specific ADRs live in each repo.

## Two-listener model

The service binds two ports on one process, with opposite trust boundaries:

| Listener | Default port | Serves | Trust level |
|---|---|---|---|
| **Public** | 9585 | `/proposals` (POST), `/proposal/:id` (GET, DELETE), `/proposals/by-sub-solver` (GET), `/proposals/:orderUid` (GET), `/buffer-balance` (GET) | Internet-reachable |
| **Internal** | 9586 | `/solve`, `/notify` | Firewalled, driver-only |

They never share a socket. A `/solve` response contains the full standing proposal book for an auction — amounts, routes, and signatures, all MEV-relevant — so it must not be reachable from the public internet. An optional bearer token on `/solve` provides defense in depth.

## Request flow

### Proposal ingestion (public)

```mermaid
flowchart LR
    SS[Sub-solver] -->|POST /proposals| PR[Parse + verify signature]
    PR --> EX[Expiry window check]
    EX --> V[Escrow + simulation validation]
    V -->|pass| C[Candidate in memory]
    C --> R200[200 candidate + id]
    V -->|fail| R400[400 rejected + reason]
```

`POST /proposals` checks the signature, expiry, escrow, order envelope, and simulation before returning. The envelope rejects same-asset orders with `NoSameAssetOrders`. A `200` means the proposal is a candidate. A `400` means it failed validation or the auction is unavailable. Candidates remain in memory until selection; a restart loses them.

Before simulation, require `effectiveBalance >= MIN_COLLATERAL`. After simulation, check exposure against the available collateral. Admission is concurrent and can exceed escrow; see [collateral gates](design-document#collateral-gates-and-deployment-penalty-cap).

The service resolves the instance from the declared `subSolverAddress`, reads its domain, and verifies the signature with ECDSA or EIP-1271. See [proposal schema](design-document#proposal-schema).

### Solving (internal)

```mermaid
flowchart LR
    D[CoW Driver] -->|POST /solve<br/>auction + gas price| E[Solver engine]
    E --> P[Prefetch escrow balances\nmulticall, all known sub-solvers]
    P --> F[Read candidate snapshot]
    F --> S[Score: surplus - gas\nper proposal]
    S --> W[Pick highest per order]
    W --> C[Build settlement\ninteractions]
    C --> R[Return solutions]
```

`/solve` scores the candidate snapshot with cached gas estimates and picks one proposal per order. It writes selected proposals to `proposals` and unselected candidates to `proposals_log` before returning. The proposal ID is the solution ID. No route simulation runs on this path. Target latency: p99 < 100ms.

### Settlement outcomes (internal)

Driver cancellations use `settleFailed / DriverCancelled`; mined reverts use `settleFailed / SettlementReverted`. A cancellation requires matching start and abandonment evidence before the non-settlement debit is eligible. Late confirmed outcomes can correct it. Preserve signed or landed debit evidence for reconciliation.

The CoW driver reports outcomes through `POST /notify`. BYOS uses the proposal ID to look up the live row, then the permanent log. See [settlement outcomes](design-document#settlement-outcomes) for notification handling and late corrections.

## Background workers

### Outcome worker

Every `OUTCOME_WORKER_INTERVAL_SECS` (default 60 seconds), check submitted proposals that have waited about two minutes. A recent on-chain `Trade` event gives `Lost/SolverOutbid`; no event gives `Lost/UnknownOutput`. Late driver outcomes can correct either result. A missing outcome alone does not prove that a penalty is due.

### Penalty loop

Processes Track A debits and post-settlement buffer accounting:

1. For each `settleFailed` / `SettlementReverted` proposal (including legacy null reasons with a settlement hash): fetch settlement tx receipt, compute `gas_used × effective_gas_price + frozen c_l`, call `escrow.debit(subSolver, amount, txHash)`.
2. For each eligible non-settlement attempt: call `escrow.debit(subSolver, frozen c_l + 25,000 × frozen auctionGasPrice, orderUidHash)`. Requires matching start and abandonment evidence. Retries use the stored amount; missing inputs go to reconciliation.
3. **Buffer ledger** — for each `Settled` proposal where `minBuyAmount < quoteBuyAmount` and no ledger entry exists yet: read the `Executed` event's `delta` from the settlement tx receipt, compute the signed gap (`quoteBuyAmount − delta`), convert to native token at the auction's reference price (stored in the `proposals_log` row), and insert a `buffer_entries` row. Positive entries mean under-delivery (debit); negative entries mean over-delivery (credit). Over-delivery credits offset future shortfalls but are never paid out. Then, for each affected sub-solver: sum uncleared entries. If the outstanding balance exceeds `MIN_COLLATERAL / 5`, request collection of the full balance from escrow in one transaction, close the batch after confirmed collection even if partial, and emit a `bufferDebited` audit event with actual collection and shortfall. BYOS absorbs the shortfall without retaining debt.
4. Confirm collection from exactly one `Debited` event from the configured Escrow, with matching sub-solver and reason. A partial or zero collection is a successful debit; do not retry for the shortfall. Missing, duplicate, or mismatched evidence goes to retry/reconciliation.
5. Before finalizing the source, persist `debit_operations.collected_amount` and `shortfall`; `amount` stays the requested amount. For Track A, set `proposals_log.penalty_tx_hash` and keep the proposal status unchanged.
6. Audit events use `amount` for the collected amount and add `requestedAmount` and `shortfall`. Older events may omit these fields.
7. Retry up to 10 times on transient failures, then park for operator investigation.

To recover a shortfall for penalties the sender incurred before a transfer, trace collateral through completed `Transfer` events. For each recipient, cap the debit at the lesser of the remaining shortfall and the collateral traced to that recipient; Escrow does not enforce this cap. Reduce the remaining shortfall by each `Debited.amount`. BYOS covers the rest.

## Proposal lifecycle

| State | Location | Cancellable? |
|---|---|---|
| `Candidate` | Memory, until selection | Yes |
| `Submitted` | `proposals`, until an outcome | No |
| Terminal outcome | `proposals_log` | No |

Terminal rows leave `proposals` immediately. Reads fall back to `proposals_log`, which retains the outcome. See [the state diagram and transitions](design-document#proposal-lifecycle).

## Persistence

| Table | Purpose |
|---|---|
| `proposals` | Submitted proposals awaiting an outcome |
| `proposals_log` | Permanent proposal history, including terminal outcomes and auction prices |
| `audit_events` | Append-only event history and dispute evidence |
| `buffer_entries` | Signed delivery gaps; clear net debt above `MIN_COLLATERAL / 5` |
| `debit_operations` | Durable escrow debit queue; `amount` is requested liability, nullable `collected_amount` and `shortfall` hold receipt evidence; `proposals_log.penalty_tx_hash` records completion |
| `settlement_attempts`, `settlement_attempt_members`, `settlement_notifications` | Attributed start, abandonment, and chain-outcome evidence |

Audit events are written by a background worker after the proposal write commits. A crash between those writes can leave a state change without its audit event.

## Scoring

`score = surplus - gas`. Calculate surplus from `effectiveBuyAmount = min(simulationBuyAmount, quoteBuyAmount)` and the order's limit, using auction reference prices. Gas is the signed-allowance estimate plus the 30,000 gas buffer, multiplied by the auction gas price. The driver applies protocol fees and scores the encoded solution again.

Gas profitability is mandatory. The service no longer supports the `USE_GAS_PROFITABILITY` opt-out.

## Gas cut

Keep the estimated settlement gas cost in sell-token atoms:

```
estimated_gas = simulated_transaction_gas + (signed_gas_limit - simulated_execute_gas)
cut_in_wei = (estimated_gas + 30_000) * effective_gas_price
cut_in_sell_tokens = ceil(cut_in_wei * 10^18 / sell_token_price)
```

Return the cut in the fulfillment's `fee` field. Skip a proposal if the cut would exceed the user's signed limit. See [gas accounting](design-document#gas).

## Key design decisions

### Sync ingestion

`POST /proposals` validates once and returns `200` for a candidate or `400` for rejection. The candidate store does not enforce nonce uniqueness or return the original ID on replay. Use a new nonce for each new route; the Trampoline enforces replay protection on-chain.

### No chain watcher

The driver supplies settlement outcomes. There is no continuous block scanner. The outcome worker checks recent on-chain trades when a notification is missing. Late notifications can correct the provisional `lost` state.

### Owner-scoped reads

All `GET` endpoints require an EIP-712 signature, and the recovered signer scopes the response. Non-owners get `404`, not `403`, to prevent existence-oracle attacks.

### First-revert-terminal simulation

A proposal that fails simulation once is not re-simulated.

### Profitability gate

A score of zero or less rejects as `Unprofitable` at validation and selection.

### Proposal lifetime cap

`validUntil` more than 5 minutes in the future is rejected at ingestion. This limits how long a signed route remains valid.

### One sub-solver per settlement transaction

The per-sub-solver Trampoline CREATE2 address in the calldata identifies which sub-solver's route ran. The driver's `SolutionMerging` is set to `Forbidden` to prevent silent batching.

### Compare-and-swap transitions

All state transitions check the expected current state before updating. Zero rows affected means a concurrent transition won — a notification or outcome worker completed first. No stale overwrites.

Penalty caps are frozen with auction attribution before bidding. Validation
prices are separate from auction evidence; legacy unsnapshotted events use
`MIN_COLLATERAL`. Retention preserves unresolved penalty evidence. Buffer clearing
charges the full net debt only above `MIN_COLLATERAL / 5`; negative credits never
increase collateral available for gas or Track A penalties.

## Signed execution gas budget

Every new proposal carries a signed `gasLimit`. Keep it unchanged through ingestion, selection, execute encoding, and history. Store it as TEXT; historical rows stay NULL. Decode the five-field `Executed` event for the new generation and keep the four-field ABI for historical receipts. Preserve raw full-settlement `gasUsed` separately from `estimatedGas = gasUsed + (gasLimit - Executed.gasUsed)`. Use estimatedGas plus the 30,000 buffer for scoring, gas cuts, profitability and new-proposal collateral. Preserve simulated refunds; the outside-body residual can be negative. Estimated values are decimal TEXT, without backfilling historical financial terms. No unused-allowance rebate or extra service-level gas-budget cap is applied. Driver headroom remains separate from this pricing policy.
See [the budget definition](design-document#signed-execution-gas-budget).
