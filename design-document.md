# BYOS design document

The normative specification for BYOS. Where an implementation disagrees with this document, the implementation is wrong — unless this document carries a dated revision note saying otherwise.

Vocabulary is defined once, in [the glossary](glossary). CoW protocol mechanics this design rests on are under [fee collection](reference/cow-fee-collection), [slashing policy](reference/cow-solver-slashing-policy), [auctions](reference/solver-auctions), and [CIPs](reference/solver-cips). Rationale for individual decisions lives with the code, in the ADRs of [`byos-contracts`](https://github.com/bleu/byos-contracts/tree/main/docs/adr) and [`byos-service`](https://github.com/bleu/byos-service/tree/main/docs/adr); those ADRs cite the sections below and do not restate them.

## Citable sections

These anchors are the interface between this document and every ADR that cites it. Treat them as stable: heading text may be reworded only in ways that preserve the anchor, and removing or renaming one is a breaking change that requires updating the citations in all three implementation repos.

| Anchor | Covers |
|---|---|
| [`#overview`](#overview) | What BYOS is, its components, how the protocol sees it |
| [`#order-flow`](#order-flow) | Value flow through a settlement, all three outcomes |
| [`#trampoline`](#trampoline) | The sandbox contract as a whole |
| [`#topology`](#topology) | One instance per sub-solver, CREATE2, deployment timing |
| [`#execution-authority`](#execution-authority) | Who may call `execute`, and what it verifies |
| [`#escrow`](#escrow) | Collateral ledger as a whole |
| [`#escrow-roles`](#escrow-roles) | Owner, operator, submitter |
| [`#withdrawal-and-freeze`](#withdrawal-and-freeze) | Cooldown, all-or-nothing exit, freeze, pause |
| [`#collateral-transfers`](#collateral-transfers) | Transfer cooldown, execution, and recipient exposure |
| [`#proposal-schema`](#proposal-schema) | The EIP-712 signed struct and domain |
| [`#proposal-api`](#proposal-api) | HTTP surface, authentication, rate limiting |
| [`#proposal-lifecycle`](#proposal-lifecycle) | State machine, simulation, retention |
| [`#solver-engine`](#solver-engine) | Selection, scoring, settlement crafting |
| [`#single-order-solutions`](#single-order-solutions) | One order per proposal and solution |
| [`#gas`](#gas) | The gas cut and how CoW fees actually work |
| [`#penalties`](#penalties) | The penalty schedule as a whole |
| [`#track-a`](#track-a) | Revert, deadline, and non-settlement debits |
| [`#post-settlement-buffer-accounting`](#post-settlement-buffer-accounting) | Buffer ledger, threshold clearing |
| [`#track-b`](#track-b) | EBBO and fairness passthrough |
| [`#attribution`](#attribution) | Mapping a settlement back to a sub-solver |
| [`#residue`](#residue) | Surplus custody and stray tokens |

## Implementation status

What is specified here versus what exists today. `n/a` means the section does not constrain that repo.

| Section | byos-contracts | byos-service (Rust) | byos-service-ts |
|---|---|---|---|
| [`#order-flow`](#order-flow) | implemented | implemented | implemented |
| [`#topology`](#topology) | implemented | implemented | implemented |
| [`#execution-authority`](#execution-authority) | implemented | implemented | implemented |
| [`#escrow`](#escrow) | partial | partial | partial |
| [`#proposal-schema`](#proposal-schema) | implemented | implemented | implemented |
| [`#proposal-api`](#proposal-api) | n/a | implemented | implemented |
| [`#proposal-lifecycle`](#proposal-lifecycle) | n/a | implemented | implemented |
| [`#solver-engine`](#solver-engine) | n/a | implemented | implemented |
| [`#gas`](#gas) | n/a | implemented | implemented |
| [`#penalties`](#penalties) | partial | partial | partial |
| [`#residue`](#residue) | implemented | n/a | n/a |

The Escrow interface below is the target for rollout. Before rollout, the services must read the amount collected and the shortfall from the `Debited` event. Track B operations (freeze, unfreeze) are manual in v1.

## Overview

BYOS is a bonded CoW solver that does not compute routes. It sells its solver seat as a service: any external party may submit a signed route for a specific order, backed by collateral, and BYOS bids the best one it holds. From the protocol's side nothing is unusual — BYOS is one ordinary bonded solver, and the sub-solver relationship is entirely internal.

### Why BYOS exists

Becoming a CoW solver today is a gated process:

| Requirement | Standard pool (CIP-7) | Reduced pool (CIP-44) |
|---|---|---|
| Capital | $500,000 in stablecoins + 1,500,000 COW | $50,000–$100,000 + 500,000–1,000,000 COW |
| Governance | Deploy a Gnosis Safe with CoW DAO as sole signer | Same Safe requirement |
| Vouching | Vouched by an existing solver or the DAO | Core-team approval required |
| Onboarding | Shadow competition and testing on Sepolia before mainnet access | Same requirement |
| Compliance | KYC through the vouching solver's pool | Same |

An external router that can find good routes has no way to participate without a bonding pool willing to vouch for it and significant locked capital. To participate in BYOS, a router must deposit collateral, pass the collateral checks, sign an EIP-712 message, and return a route.

### Responsibility split

| | Sub-solver | BYOS |
|---|---|---|
| **Route computation** | Responsible | Not involved |
| **Transaction submission** | Not involved | Responsible (via CoW driver) |
| **Scoring and auction bidding** | Not involved | Responsible |
| **Revenue from own venue fees** | Keeps any fees their route earns at the DEX level (e.g., LP fees on a pool they operate) | Not involved |
| **Surplus and residue** | May retain unswept tokens as reclaimable residue ([details](#residue)) | Keeps output delivered above the floor as settlement slippage |
| **Gas cut** | Not charged directly | Retains the estimated gas cost on every settled trade ([details](#gas)) |
| **CoW solver rewards** | None in v1 — no reward pass-through | Retains 100% of CoW rewards earned under its bonded solver seat |
| **Escrow risk** | Bears Track A (revert) and Track B (EBBO) penalties | Absorbs shortfall when escrow is insufficient |

### Components

Three components carry that:

1. **Contracts** — an **Escrow** holding sub-solver collateral, and a per-sub-solver **Trampoline** that executes routes in a per-sub-solver sandbox. Immutable, no proxies, no upgrade keys.
2. **Service** — a proposal API where sub-solvers submit signed routes, a solver engine answering the CoW driver's `/solve`, and background workers for validation, settlement outcomes, and escrow operations.
3. **Policy** — the penalty schedule and attribution model that lets BYOS recover from a sub-solver what CoW charges BYOS.

BYOS requires **no changes to the CoW auction or competition**. It is a black box to the protocol and a vanilla solver engine to the driver, which CoW itself runs under the bonding pool arrangement.

The design problem is that CoW's safety model does not fit. `settle` is `onlySolver`, gated by a manager-curated allowlist; vouched solvers post a bond; a circuit breaker slashes or jails misbehavior. CoW trusts a permissioned, bonded set and punishes them rather than constraining what interactions may do. Sub-solvers are permissionless and unbonded — exactly the actor that model refuses to let near `settle`.

So BYOS rebuilds the boundary structurally rather than socially. The Trampoline replaces the `onlySolver` allowlist with a sandbox. Escrow replaces the DAO bond. Debit and slash replace circuit-breaker slashing.

## Order flow

How a single order moves through `GPv2Settlement` and a sub-solver's Trampoline instance, and how the outcomes differ.

Actors:

- **BYOS driver** — builds and submits the settlement, authoring the funding transfer and the `execute` call. Run by the CoW core team.
- **`GPv2Settlement`** — CoW's settlement contract. Holds funds; runs intra-interactions as itself.
- **Trampoline** — the sub-solver's instance. May hold reclaimable residue, with no allowance over the settlement.
- **Route venues** — the DEXes the route hits.
- **Sub-solver** — signs the route offline (EIP-712), never executes on-chain.

The funding transfer and `execute` are separate interactions because they run in different `msg.sender` contexts. The transfer-in runs as the settlement, which owns the funds; the route runs as the Trampoline. That split keeps the route from ever holding the settlement's spend authority.

Inside `execute`, the instance records the settlement's buy-token balance, runs the sub-solver's signed route, and reverts unless the settlement's buy-token balance grew by at least `minBuyAmount` — the signed floor. The route delivers output directly to settlement or includes an optional signed self-call to `sweepToken`. There is no automatic sweep.

### Happy path

The route delivers at least `minBuyAmount` of buy token to settlement, the delta check passes, the settlement pays the user, and BYOS's buffer nets to zero. Output delivered above the floor sits in settlement as BYOS-owned slippage, returned by CoW's weekly accounting. Unswept tokens remain in the instance as sub-solver-reclaimable residue.

```mermaid
sequenceDiagram
    autonumber
    participant D as BYOS Driver
    participant S as GPv2Settlement
    participant T as Trampoline
    participant R as Route venues

    Note over D: Route signed offline (EIP-712)
    D->>S: settle(batch)
    S->>S: pull user sellAmount into Settlement
    S->>T: sellToken.transfer(trampoline, sellAmount)
    S->>T: execute(proposal, route, signature)
    T->>T: onlySettlement + submitter + validUntil + signature checks
    T->>T: record Settlement's buyToken balance (from proposal)
    T->>R: run route interactions
    R-->>T: buyToken produced (>= minBuyAmount)
    T->>T: signed self-call sweepToken(buyToken)
    T->>S: transfer full buyToken balance
    T->>T: assert Settlement buyToken delta >= minBuyAmount
    S->>S: transferToAccounts pays the user
    S-->>D: settle() succeeds
    Note over S: anything above the floor stays here as<br/>BYOS-owned slippage, returned weekly
```

A route may also deliver output to the settlement directly instead of to the instance. The delta check measures what the settlement actually received, so both shapes pass.

### Shortfall

The delta check fails and reverts the whole settlement. No trade, and BYOS's buffer is untouched. Below `minBuyAmount` nothing settles: the guard is an explicit assertion on the settlement's balance growth, so it also catches routes that deliver output somewhere other than the settlement.

```mermaid
sequenceDiagram
    autonumber
    participant D as BYOS Driver
    participant S as GPv2Settlement
    participant T as Trampoline
    participant R as Route venues

    D->>S: settle(batch)
    S->>T: sellToken.transfer(trampoline, sellAmount)
    S->>T: execute(proposal, route, signature)
    T->>T: record Settlement's buyToken balance (from proposal)
    T->>R: run route interactions
    R-->>T: buyToken produced (< minBuyAmount)
    T->>T: signed self-call sweepToken(buyToken)
    T->>S: transfer full buyToken balance
    T--xT: delta check fails: balance grew less than minBuyAmount
    S--xD: settle() reverts, no state change
    Note over D: buffer never net-drained,<br/>sub-solver eats the Track A debit
```

### Buy orders

Same mechanism, different slack. A buy order fixes the user's output, so the input is over-provisioned: the full signed `sellAmount` is pushed in and the route consumes only what it needs. The route delivers buy-token output to settlement; unconsumed sell tokens remain reclaimable unless the signed route explicitly returns them. The delta check is identical — the settlement's buy-token balance must grow by at least the floor. For a buy order, `minBuyAmount` must equal `quoteBuyAmount` and must equal `order.buyAmount`.

```mermaid
sequenceDiagram
    autonumber
    participant D as BYOS Driver
    participant S as GPv2Settlement
    participant T as Trampoline
    participant R as Route venues

    D->>S: settle(batch)
    S->>S: pull user's executed sell amount<br/>(fee wedge included, stays in Settlement)
    S->>T: sellToken.transfer(trampoline, sellAmount) — raw signed input
    S->>T: execute(proposal, route, signature)
    T->>R: run route: consumes part of the input
    R-->>T: buyToken produced (>= minBuyAmount)
    T->>T: signed self-call sweepToken(buyToken)
    T->>S: transfer full buyToken balance
    T->>T: assert Settlement buyToken delta >= minBuyAmount
    S->>S: transferToAccounts pays the user exactly buyAmount
    S-->>D: settle() succeeds
```

Nothing above is specific to an order kind. For either kind the instance receives the signed `sellAmount`, runs the route, delivers output as authorized by the signed interactions, and `execute` asserts the same buy-token delta floor. What changes is which amount the user fixed, and therefore where the slack shows up:

| | Sell order | Buy order |
|---|---|---|
| User fixes | `sellAmount`; the route normally consumes all of it | `buyAmount`, the exact amount owed to the user |
| Floor means | the minimum output the sub-solver commits to deliver | at least the user's exact `buyAmount` (`minBuyAmount == quoteBuyAmount`) |
| Typical leftover | buy-token over-delivery above the floor | unconsumed sell token, reclaimable unless explicitly returned |

BYOS does not admit same-asset orders, including same-token hook orders. The delta floor does not make them safe: the driver's clearing prices are keyed by token, so they cannot give one asset independent sell and buy prices, and the payout can exceed the route output and consume settlement buffers. The service rejects them with `NoSameAssetOrders` before simulation ([envelope check](#simulation)). This is a service rule; the Trampoline still accepts equal token addresses.

### The outcomes at a glance

| Route delivery vs floor | Delta check | Settlement | Extras (surplus, unconsumed input) |
| --- | --- | --- | --- |
| Exactly the floor | passes | succeeds | none |
| Above the floor | passes | succeeds | swept to the settlement; BYOS-owned slippage, returned weekly |
| Below the floor | reverts | reverts | none — no trade |

### Floor and ceiling: `minBuyAmount` and `quoteBuyAmount`

The proposal carries two signed buy-amount fields. `minBuyAmount` is the floor — the hard revert threshold the delta check enforces on-chain. `quoteBuyAmount` is the ceiling — the clearing-price commitment BYOS uses for scoring, gas-cut sizing, and settlement encoding. When `minBuyAmount` equals `quoteBuyAmount`, the behavior is the same as a fixed-amount proposal.

**Sell orders.** `sellAmount` equals the order's sell amount. V1 service configuration requires `minBuyAmount == quoteBuyAmount`. The retained contract/validation model can express a gap for a future policy: when a sub-solver sets `minBuyAmount` lower than `quoteBuyAmount`, the sub-solver opts into loose slippage. The delta check enforces `minBuyAmount`. The clearing price uses `quoteBuyAmount`. The validation envelope enforces `order.buyAmount <= minBuyAmount <= quoteBuyAmount`.

After a successful settlement, if the route delivered less than `quoteBuyAmount`, the difference is charged against the sub-solver's escrow. This is not a penalty — it mirrors how CoW charges BYOS for the same gap. The difference `quoteBuyAmount − delta` is converted to native token at the auction's reference price and debited from escrow. If the route over-delivers (`delta > quoteBuyAmount`), the over-delivery is recorded as a credit that offsets future shortfalls but is never paid out.

**Buy orders.** The same struct fields exist, but loose slippage does not apply. In a sell order the sub-solver promises to deliver tokens. In a buy order the promise is to consume fewer tokens. BYOS has no mechanism to source the extra tokens (those not priced into the clearing price) for the sub-solver. A sub-solver who wants loose slippage on buy orders must pre-fund their Trampoline instance with buffer tokens. The validation envelope hard-rejects any buy-order proposal where `minBuyAmount != quoteBuyAmount`.

**Partially fillable orders** follow the same rules. The envelope validates `minBuyAmount` and `quoteBuyAmount` against the proportionally scaled limit price.

Where the fee wedge sits for each order kind, with worked numbers, is in [`reference/cow-fee-collection`](reference/cow-fee-collection) and summarized under [`#gas`](#gas).

## Trampoline

### Topology

**One Trampoline instance per sub-solver address.** Instances live at a deterministic CREATE2 address keyed by the proposal's declared and signature-verified sub-solver address. Counterfactual, no registry, no governance step: the address is computed, not tracked.

A Trampoline is needed at all because in `GPv2Settlement.settle`, every interaction executes as a bare `call` from the settlement contract. `msg.sender` is `GPv2Settlement`, which holds all buffers and can be made to grant any approval; the only target it hard-blocks is the vault relayer. Permissionless sub-solver code must never run in that context. The Trampoline re-runs the interactions as itself, within its own per-sub-solver balance and allowances.

Containment is structural, not filtered. A recognize-and-block approve filter cannot carry the boundary, because "grant an allowance" has shapes a filter misses — `Permit2.approve` uses a different target and selector yet still grants a drainable allowance on a real token. Each sub-solver reaches only its own instance and cannot acquire settlement authority through it.

Topology governs what happens to persistent state. The Trampoline grants ERC20 approvals to sub-solver-chosen targets and may retain residue. A planted approval exposes that sub-solver's own remaining balance; per-instance isolation prevents it from reaching another sub-solver's balance.

The settlement flow is:

1. `GPv2Settlement` transfers exactly `sellAmount` of `sellToken` into the instance.
2. The instance runs the complete signed interactions, including approvals and delivery to settlement. Delivery can use a venue recipient, an explicit transfer, or an optional self-call to `sweepToken`.
3. `execute` reverts unless the settlement's buy-token balance grew by at least `minBuyAmount`.
4. Unswept tokens remain reclaimable by the sub-solver.

Approvals are not reset to zero and cannot be generically enumerated. A standing approval can spend the instance's residue, so sub-solvers should claim promptly and manage their approvals. Failed settlements revert atomically, rolling back approvals and transfers made in the attempt.

The approve filter is best-effort defense in depth. The sub-solver signs the complete route, including its own approvals; BYOS can accept or reject it, never append or patch interactions. Per-instance isolation and the settlement balance-delta check carry the boundary.

`sweepToken` supports ERC20 only, including wrapped native tokens. Native ETH left on the instance is reclaimable with `claimToken(BUY_ETH_ADDRESS, recipient)`.

**Deployment happens at escrow-deposit time, paid by the sub-solver.** `Escrow.deposit()` triggers the factory's idempotent `ensureDeployed` for the credited sub-solver. Before it accepts a proposal, BYOS requires code at the instance address in finalized state (`eth_getCode` at block tag `finalized`). `addressOf` only computes the CREATE2 address and does not prove deployment. BYOS caches the address only after this check passes. If the check fails, the proposal is rejected with `TrampolineNotFinalized`. An RPC error does not bypass the check. Simulation and collateral checks use current state. Settlements have no on-chain existence guard.

Per-instance isolation earns its keep on three things a shared trampoline cannot offer: it confines any un-sweepable residual to its originating sub-solver, it permits safe approval reuse for gas, and it gives on-chain attribution ([`#attribution`](#attribution)).

### Execution authority

`execute` is callable only when all of the following hold:

- `msg.sender == GPv2Settlement` — a settlement context.
- `tx.origin` holds the Escrow's `SUBMITTER_ROLE` — a settlement submitted by BYOS.
- The sub-solver's EIP-712 signature over the route verifies, and `validUntil` has not passed.
- The proposal nonce has not been consumed by successful execution or [on-chain cancellation](#on-chain-proposal-cancellation) on the instance.

**Signature-gating** exists so a reverted settlement self-evidences exactly what the sub-solver authorized: the signed data is in the calldata, recoverable from the transaction. This makes Track A debits verifiable by any third party rather than only by BYOS. Without it, BYOS could substitute different interactions, submit a settlement that reverts, and debit the sub-solver for a fault it manufactured.

**The submitter gate** exists because once BYOS settles a proposal, its signature and route are public calldata. While `validUntil` is live, any other allow-listed CoW solver could replay or front-run the `execute` in its own settlement, rerunning the signed route outside BYOS's control and muddying attribution. `SUBMITTER_ROLE` is granted by the Owner on the Escrow, which therefore acts as the submitter registry for its contract generation. It covers both the allow-listed solver EOA and, for CoW's `Solver7702Delegate` parallel path, each approved auxiliary account — there the auxiliary account, not the solver EOA, is `tx.origin`.

Rotation is a `grantRole` or `revokeRole` call on the Escrow, not a redeploy. The submitter set must stay in sync with the 7702 delegate's approved callers: those are immutable constructor arguments, so rotating an auxiliary key means a new delegate deploy, a fresh EIP-7702 authorization, and matching role changes. An auxiliary account missing its grant fails settlements at the Trampoline; it does not create risk.

The instances are therefore not dependency-free: `execute` performs two staticcalls into the Escrow per settlement. A compromised Owner could block settlements by revoking all submitters, which is no worse than the pre-existing Owner trust.

## Escrow

A per-chain, native-token **ERC20 contract** holding sub-solver collateral keyed by sub-solver address. Tokens are minted 1:1 with deposited ETH and burned on withdrawal or debit. `balanceOf` is the single source of truth, with the invariant `totalSupply() + accumulatedDebits == address(this).balance`.

Anyone may deposit for a sub-solver with no pending withdrawal. The sub-solver withdraws subject to a cooldown. BYOS holds an exclusive debit function. This collateral is the *only* sub-solver capital BYOS touches — trade capital flows atomically through `GPv2Settlement` into the Trampoline and back.

**Authorization is blanket, not per-proposal.** Depositing grants BYOS standing debit authority up to the sub-solver's balance. On-chain EIP-712 verification per debit was rejected: it adds gas and complexity for marginal benefit, since the operator is already a trusted role and sub-solvers have an off-chain relationship with BYOS.

`debit` burns the lesser of the requested amount and the account's balance. It can collect zero. The `Debited(subSolver, amount, shortfall, reason)` event gives the collected `amount` and the unpaid `shortfall`; their sum is the request. The operator can debit during a pause, a freeze, or a pending withdrawal.

The contract is a **dumb ledger**. It enforces bounds — who may debit, cooldown, pause, freeze, transfer restrictions — but never the correctness of a debit's reason. Reserve calculations, proposal eligibility, and transfer-chain debit caps live in the service.

**Deployment is immutable.** No proxy, no upgrade key. A v2 means a new deployment. The Escrow's constructor deploys the Trampoline factory itself, taking the `GPv2Settlement` address rather than a factory address: instances bind to the Escrow as their submitter registry, and the factory needs the Escrow address before the Escrow could otherwise exist. Escrow, factory, and instance domains therefore form one deployment generation.

### Escrow roles

- **Owner** — a secure wallet, multisig or Safe. Sets the operator, configures the withdrawal and transfer cooldowns, grants and revokes `SUBMITTER_ROLE`, transfers ownership, and receives all debited funds. Ownership transfer is two-step (`transferOwnership` then `acceptOwnership` by the nominee) so an address typo cannot brick the contract.
- **Operator** — an EOA living in the BYOS service, for automated operation: `debit`, `freeze`, `unfreeze`, `pause`, `unpause`. Cannot withdraw funds or change configuration.
- **Submitter** (`SUBMITTER_ROLE`) — the EOAs the service submits settlements from. Holds no escrow authority at all; the role exists only because `Trampoline.execute` gates on `tx.origin` ([`#execution-authority`](#execution-authority)).

The operator's key is the exposed one, since it lives in the service. If it is compromised, the attacker can debit sub-solver balances, but those funds go to the Owner, not the attacker, and the Owner can replace the operator immediately. That bounds a key compromise to griefing rather than theft. Granting submitters is deliberately Owner-only: giving the operator that power would let a compromised operator authorize a rogue submitter, pass the Trampoline's gate, and replay signed routes.

`withdrawDebits()` is callable by anyone, and funds always go to the Owner address. That allows automated sweeping by keepers or the service without the Owner's cold wallet signing.

### Withdrawal and freeze

Withdrawal is **all-or-nothing with a cooldown**:

- `requestWithdrawal()` — the sub-solver signals intent to withdraw the entire balance. The request cancels any pending outgoing transfer. Effective balance drops to zero, so the sub-solver is offline for new proposals. The withdrawal cooldown starts.
- `executeWithdrawal()` — after the cooldown expires, the full remaining balance is withdrawn. No partial withdrawals.
- `cancelWithdrawal()` — aborts the request, effective balance restores. Callable regardless of freeze state, since funds staying in the contract is always safe.

All-or-nothing eliminates balance fragmentation and the withdraw-after-known-revert race. A sub-solver reducing its position does a full cycle.

**Freeze** is per-address and operator-controlled. It blocks withdrawal execution and blocks transfer requests and execution if either account is frozen. It does not affect effective balance — reserve logic is a service concern. Deposits to a frozen address are allowed, so collateral can be topped up during an investigation. A pending withdrawal request survives a freeze: after unfreeze the sub-solver can execute immediately, with the cooldown already served. There is no on-chain freeze timeout or dispute mechanism; the Owner can replace an unresponsive operator.

**Pause** is global and operator-triggered. It blocks transfer requests, transfer execution, and withdrawal execution. Deposits, debit collection, and request cancellations stay available during a pause.

A newly confirmed collection shortfall triggers a global Escrow pause and an operator alert. The service does not automatically freeze or unfreeze individual addresses. Unpause is manual. Pausing blocks collateral transfers and withdrawal execution, but BYOS continues bidding and settling under normal collateral checks; deposits and operator debits remain available. A top-up does not automatically unpause. A frozen address is not automatically barred from bidding, because it can be frozen for unrelated reasons.

**Reserve and FX policy is off-chain.** There is no on-chain reserve multiplier. For Track B, the service converts the claim amount to a native-token equivalent via CoW's quote API, the operator debits that amount, and the service tracks a 5× reserve off-chain against pending claims, reducing the sub-solver's service-level effective balance. That buffer covers token appreciation over an investigation window of up to three months; beyond 5×, BYOS absorbs the tail. The multiplier is a service parameter, tunable without a contract change.

Escrow has no on-chain dispute mechanism, freeze timeout, or challenge window. It limits collection to the account's balance. The BYOS service applies penalty caps and handles disputes ([`#penalties`](#penalties)).

### Collateral transfers

Transfers let sub-solvers rotate keys without withdrawing and redepositing collateral. The transfer cooldown is separate from the withdrawal cooldown. A sender can have one pending transfer. The recipient cannot be the sender or the zero address, and the amount must be greater than zero. A request leaves both token balances unchanged but sets the sender's effective balance to zero. The sender cannot submit new proposals, but the operator can still debit the sender.

After the transfer cooldown, anyone can call `executeTransfer(sender, id)` with the ID of the sender's current request. The request fixes the recipient and amount. The recipient does not need to send a transaction. On execution, Escrow clears the request, moves the full amount, and deploys the recipient's Trampoline if necessary. ERC-20 `transfer`, `transferFrom`, and `approve` revert.

At request and execution, Escrow must be unpaused, both accounts must be unfrozen, and neither account can have a pending withdrawal. The sender's balance must cover the full amount. If the balance drops below that amount, the request stays open but cannot execute. The sender can cancel the request or add collateral.

A recipient can lose collateral for penalties the sender incurred before the transfer. Any manual recovery from a recipient must be capped at the lesser of the remaining shortfall and the collateral traced to that recipient. Escrow does not trace collateral or enforce this cap. V1 does not automatically trace and debit recipients; the operator reviews the incident after a global pause. Transfer cooldowns reduce immediate evasion but do not guarantee recovery through an arbitrarily long service outage.

### Escrow interface

The authoritative signatures and natspec live in [`src/interfaces/`](https://github.com/bleu/byos-contracts/tree/main/src/interfaces) in the contracts repo. The shape:

```solidity
// Owner-only
function setOperator(address newOperator) external;
function setCooldownPeriod(uint256 period) external;
function setTransferCooldownPeriod(uint256 period) external;
function transferOwnership(address newOwner) external;
function acceptOwnership() external;         // only the pendingOwner

// Operator-only
function debit(address subSolver, uint256 amount, bytes32 reason) external;
function freeze(address subSolver) external;
function unfreeze(address subSolver) external;
function pause() external;
function unpause() external;

// Sub-solver
function requestWithdrawal() external;
function executeWithdrawal() external;
function cancelWithdrawal() external;
function requestTransfer(address recipient, uint256 amount) external returns (uint256 id);
function cancelTransfer(uint256 id) external;

// Anyone
function executeTransfer(address sender, uint256 id) external;
function deposit(address subSolver) external payable;   // also ensures the Trampoline exists
function withdrawDebits() external;                     // always pays the Owner

// Views
function balanceOf(address subSolver) external view returns (uint256);
function effectiveBalance(address subSolver) external view returns (uint256);
function transferCooldownPeriod() external view returns (uint256);
function withdrawableBalance() external view returns (uint256);
```

`effectiveBalance(S)` is zero when the account has a pending withdrawal or outgoing transfer. Otherwise it equals `balanceOf(S)`. Freeze does not affect it. `withdrawableBalance()` is the accumulated debit pool available to the Owner.

Events are the audit trail and the public record of every penalty action: `Deposited`, `Debited`, `Withdrawn`, `Frozen`, `Unfrozen`, `OperatorUpdated`, `DebitsWithdrawn`, `WithdrawalRequested`, `WithdrawalCancelled`, `CooldownPeriodUpdated`, `TransferRequested`, `TransferCancelled`, `TransferCooldownPeriodUpdated`, plus the two ownership-transfer events. A completed transfer emits the ERC20 `Transfer` event. On-chain state is kept minimal by design; cumulative history comes from events.

## Proposal schema

The EIP-712 typed data a sub-solver signs. This struct is verified twice: by the service at ingestion, and on-chain by the Trampoline at settlement. What the service accepts is therefore exactly what the sub-solver consented to execute.

```solidity
struct ProposalData {
    bytes32 orderUidHash;      // keccak256(order_uid) — ties to a specific order
    address sellToken;         // the trade's sell token, signed to prevent cross-pair reuse
    address buyToken;          // the trade's buy token, used for the balance-delta check
    uint256 sellAmount;        // route consumption the instance receives (raw, pre-fee)
    uint256 minBuyAmount;      // floor: minimum buy-token delta the contract enforces on-chain
    uint256 quoteBuyAmount;    // ceiling: clearing-price commitment used for scoring and settlement encoding
    bytes32 interactionsHash;  // keccak256(abi.encode(interactions)) — the route
    uint256 validUntil;        // expiry timestamp
    uint256 nonce;             // unique salt for signature uniqueness
    uint256 gasLimit;          // maximum measured execute-body gas, in gas units
}
```

```solidity
Eip712Domain {
    name: "BYOS",
    version: "0.1",
    chainId: <factory_deployment_chain_id>,
    verifyingContract: <trampoline_instance_address>
}
```

### Signed execution gas budget

`gasLimit` is a required positive `uint256`, sent as a decimal string in the API. It is the last field of `ProposalData`, after `nonce`. The sub-solver signs it; BYOS cannot change it.

The Trampoline reads `gasleft()` at the start of the `execute` body and again after the floor check. The difference, before refunds, is `gasUsed`. It includes access control, signature verification, nonce storage, balance reads, and all route interactions. It excludes ABI decoding, the gas-limit check, the `Executed` event, and settlement work outside `execute`.

If `gasUsed > gasLimit`, execution reverts with `Trampoline_GasLimitExceeded(gasUsed, gasLimit)` and all effects roll back. Otherwise `Executed(orderUidHash, delta, floor, ceiling, gasUsed)` reports the measurement.

**This is a post-execution check, not a gas cap.** A route can spend more than its budget before the check, and an out-of-gas error can occur first. Gas spent before a revert is still charged. A per-call cap or a separate capped executor would add overhead to every execution. The driver already simulates the full settlement and submits it with an explicit transaction gas limit; verify that limit in the deployed driver configuration.

**Choosing the budget.** Simulate with a high provisional limit, read `gasUsed` from the Trampoline's `Executed` log, and re-sign with `ceil(gasUsed * 110 / 100)`. Do not use full-settlement `call.gasUsed`. Simple clients can sign a fixed 1,000,000. The service prices the signed execution allowance using:

```
estimatedGas = simulatedTransactionGas + (gasLimit - simulatedExecuteGas)
pricedGas = estimatedGas + 30_000
```

`simulatedTransactionGas` is the raw full-transaction RPC result; `simulatedExecuteGas` is the authenticated `Executed.gasUsed` from that simulation. Require exactly one event from the expected Trampoline matching the order UID hash and signed floor/ceiling, with `0 < simulatedExecuteGas <= gasLimit`. The added headroom is nonnegative. Preserve expected refunds already reflected in the RPC result; `simulatedTransactionGas - simulatedExecuteGas` is an accounting residual and can be negative, not a literal gross measurement of outside-body gas. Refunds and outside-body costs may change at execution, so this remains an estimate.

Store raw simulation gas separately from `estimatedGas` in both live proposals and permanent history. Scoring, gas cuts, profitability and new-proposal collateral exposure use `pricedGas`, multiplied by the applicable auction gas price. Historical rows retain NULL estimates and their original financial terms. There is no extra service-level maximum beyond the positive uint256 signed budget: larger allowances worsen competitiveness and may fail profitability or user fill constraints. No rebate of unused priced allowance or extra successful-settlement gas debit is made; receipt gas continues to determine actual reverted-settlement debits.

The driver independently simulates and caps the settlement transaction. Its optional solution `gas` remains raw simulated transaction gas plus 30,000 for quote consumers; it does not set transaction execution headroom. Pricing a large signed allowance does not guarantee the driver will provide that much transaction gas. Failed execution can spend above the signed allowance before the contract reverts; admission is not a guarantee of worst-case revert collateral coverage.

**Migration.** The new type hash and the new `Executed` layout need a new contract generation and new signatures. Decode historical four-field events with the legacy ABI. Keep historical proposals without a `gasLimit`; do not backfill one.

**Amounts are raw pre-fee quotes.** `sellAmount` is the route's consumption; the fee wedge the user pays on top stays in the settlement and is never forwarded. `minBuyAmount` is the on-chain floor, enforced by the balance-delta check ([`#order-flow`](#order-flow)). `quoteBuyAmount` is the clearing-price commitment — the amount BYOS uses for scoring, gas-cut sizing, and settlement encoding. When both are equal, the behavior is a fixed-amount proposal. When `minBuyAmount` is lower, the sub-solver opts into loose slippage on sell orders ([`#order-flow`](#order-flow)). Disputes compare on-chain outcomes against the signed amounts after applying the driver's deterministic fee shift ([`#gas`](#gas)).

**`interactionsHash` is required.** Without it, BYOS could substitute different interactions while presenting the same signed amounts, then blame the sub-solver for the resulting revert. The Trampoline verifies `keccak256(abi.encode(interactions)) == interactionsHash` before executing, so substituted interactions fail signature verification. This differs from CoW order signatures, which do not sign interactions, because the threat model is inverted: sub-solvers need protection against the operator, not against the execution path.

**There is no `escrow_account` field.** The sub-solver address is the escrow key and the Trampoline CREATE2 salt. Every proposal declares `subSolverAddress`, also for EOAs, so the service can resolve the Trampoline and its signing domain. ECDSA recovery must match that address, or its EIP-1271 contract must accept the digest. One address is load-bearing three ways. Delegation — sign with key K, collateral from account E — would complicate the Escrow's dumb-ledger design and is a v2 concern. A sub-solver running multiple strategies deposits separately per address. Key rotation uses a [collateral transfer](#collateral-transfers) and gives the new address its own Trampoline instance.

**The nonce is a unique salt, enforced on-chain.** Each Trampoline instance tracks used nonces in a `mapping(uint256 => bool)`. Any `uint256` is valid until it is used by execution or [cancelled](#on-chain-proposal-cancellation) on the instance; there is no ordering rule. On-chain nonce enforcement provides hard replay protection independent of BYOS trust, at the cost of 20k gas for the first use of each nonce. Fill tracking alone would not prevent replay of `execute`, since a settlement need not include the order at all, so a third party could rerun a live proposal in a tradeless settlement. Third-party replay is additionally blocked by the submitter gate ([`#execution-authority`](#execution-authority)). Replay by BYOS's own submitter is prevented by the nonce check; `validUntil` further bounds the window.

**The payload is raw interactions**, `Vec<{target, value, calldata}>` — arbitrary calls against any DEX or protocol, executed as-is. Structured routes would let BYOS author every call and forbid sub-solver approvals outright, but they would kill any-DEX generality and require BYOS to maintain a venue registry. Containment is the Trampoline's job, structurally. The sub-solver is fully responsible for the complete route, including required hooks and approvals; BYOS can accept or reject at gatekeeping, never patch.

**Each Trampoline is a proposal-domain anchor.** `verifyingContract` is the executing instance. A signature is valid only on that instance, also when an EOA and an EIP-1271 wallet accept the same key. The domain `version` identifies signing compatibility, not a BYOS release.

**Domain discovery and frozen chain ID.** Each instance exposes ERC-5267 `eip712Domain()` and the matching `DOMAIN_SEPARATOR()`. The factory exposes only `eip712Domain()`, with its own address; that domain is used only for API read and cancellation signatures. The factory freezes the chain ID at deployment and passes it to every instance. Clients must use this chain ID, not the current RPC chain ID. Domains and CREATE2 addresses therefore do not change after a fork, and an unused proposal can execute on both fork branches if their submitters are still authorized.

**Deployment generations.** A new domain requires a new Escrow/factory generation, which gives new instance addresses. Old signatures do not verify on new instances. A new deployment does not revoke old signatures on old instances: to retire a generation, revoke every submitter on its Escrow.

### On-chain proposal cancellation

The sub-solver can call its Trampoline directly to permanently invalidate nonces. This is separate from the HTTP `DELETE` API. It works when BYOS is unavailable or has already sent the proposal to the driver. Older immutable deployments do not have this function.

```solidity
function cancelNonces(uint256[] calldata _nonces) external;
event NonceCancelled(uint256 indexed _nonce);
```

Only `SUB_SOLVER` can call it; other callers revert with `Trampoline_OnlySubSolver`, also for an empty batch. A contract sub-solver must call from its contract address. No signature, escrow balance, or BYOS approval is necessary.

Each available nonce is set in `noncesUsed` and emits `NonceCancelled`. Duplicates and used nonces are skipped. There is no reset. `execute` rejects a cancelled nonce with `Trampoline_NonceAlreadyUsed`.

A cancelled nonce blocks every proposal that uses it, for any order. Other nonces stay valid, also for the same order. To cancel all proposals for an order, cancel each of their nonces.

**Settlement races are accepted.** If the cancellation lands first, a settlement with that nonce reverts. If the settlement lands first, the cancellation cannot undo it. A revert caused by a cancellation follows the normal [Track A](#track-a) rules: cancellation is not a penalty-free exit from a committed settlement. Cancellation alone is not grounds for a debit. If BYOS knowingly submits a cancelled proposal, the revert is a BYOS orchestration failure.

**Service integration.** The service must observe `NonceCancelled`, check `noncesUsed`, and exclude cancelled proposals from validation and selection, across restarts and reorgs. The current service does not do this yet.

Cancellation applies only to that instance on that chain. It does not revoke allowances or disable a signing key. The `ProposalData` schema does not change.

## Proposal API

The public HTTP surface by which sub-solvers submit signed proposals. Field-level types, status codes, and error shapes are specified in [`apps/byos/openapi.yml`](https://github.com/bleu/byos-service-ts/blob/main/apps/byos/openapi.yml) in the service repo, which is the authority for the wire contract; this section specifies its semantics.

| Endpoint | Purpose |
|---|---|
| `POST /proposals` | Submit a signed proposal. Answers `200 OK` with an id after validation; the proposal is an in-memory `candidate`. |
| `GET /proposal/{id}` | The caller's full proposal: all amounts, tokens, interactions, simulation results, and timestamps. Falls back to the permanent log for swept proposals. |
| `GET /proposals/{order_uid}` | The caller's proposals on that order. Accepts `?includeArchived=true` to include swept proposals. |
| `GET /proposals/by-sub-solver` | All of the caller's proposals. Accepts `?includeArchived=true` to include full history. |
| `GET /buffer-balance` | The caller's outstanding buffer balance, clearing threshold, and per-proposal entries. |
| `DELETE /proposal/{id}` | Cancellation by the original signer. |

`POST` requires `subSolverAddress` for both EOA and EIP-1271 signers. It also carries `sellToken` and `buyToken` because they are part of the EIP-712 signed struct. The service validates them against the orderbook order during proposal validation.

**The verified signer is the identity.** There are no API keys, sessions, or accounts. The declared `subSolverAddress` selects the instance; the service trusts it only after the signature verifies. The address drives escrow lookups, rate-limit tiers, and Trampoline CREATE2. Callers are sub-solver servers over TLS, not browsers.

**Every read is authenticated and owner-scoped.** GET endpoints require an EIP-712 signature in the `X-Signature` header, and the recovered signer scopes the response — competitors' proposals are invisible, and even "which addresses are competing on which order" does not leak. The signed message is a dedicated type owned by the service and never verified on-chain. Reads and HTTP cancellation use the factory domain from `factory.eip712Domain()`, not the instance domain:

```solidity
struct ReadAuth {
    uint256 version;  // pinned to 1
}
```

It is a bearer signature: signed once, sent on every request, with no timestamp, nonce, or path binding. The blast radius of a leak is read access to the signer's own proposals — no writes, no cancellation, no funds — and a distinct typehash prevents replaying it as a submission or cancellation. A timestamp window would make external teams' clock drift a support burden; a nonce set would be the first per-signer auth state in the service. `version` exists because EIP-712 structs need at least one field, and bumping it invalidates all outstanding read tokens.

**Non-owners get 404, not 403**, on both `GET /proposal/{id}` and `DELETE`. A 403 would be an existence oracle: anyone could probe ids and learn how many proposals are live. The ownership check runs before the liveness check, so `DELETE`'s 409 for an already-terminal proposal is only ever seen by the owner.

**Cancellation is signed, by server-assigned id**, using another service-owned type in the same factory domain as reads:

```solidity
struct CancelProposal {
    uint256 proposalId;
}
```

Proposals are immutable. Submit a new signed proposal with a new nonce to offer a different route. Candidates can coexist until selection; a new submission does not cancel an earlier one. Nonces prevent replay on-chain; the candidate store does not enforce API idempotency.

**Ingestion is synchronous.** `POST /proposals` validates inline: parse, verify the signature, check the expiry window, then run the escrow check and settlement simulation. The service resolves `factory.addressOf(subSolverAddress)`, reads that instance's domain, and tries ECDSA recovery. If the recovered address does not match, it calls `isValidSignature` on the declared address. Domain resolution uses RPC; `/solve` does not. A `200` means the proposal passed and is a candidate. A `400 ProposalRejected` gives the typed reason in `description`. `400 NoActiveAuction` means the auction is unavailable. If it closes during validation, BYOS retains an `AuctionClosed` log entry.

**Rate limiting is two-layer and escrow-tiered.** A coarse per-IP limit sheds floods before any cryptography; a per-signer limit applies after `ecrecover`, scaled by escrow balance tier, and a signer known to be below the minimum escrow is rejected once a balance is known. That rejection applies to submission only: effective escrow balance reads as zero from the moment a sub-solver requests a withdrawal, so gating reads and cancellations too would leave a sub-solver winding down unable to cancel, or even see, the proposals it still has live. An address the service has not seen before is admitted at the lowest tier rather than rejected, since absence of a cached balance is not evidence of an empty one. The escrow balance behind the second layer is cached so rate limiting itself performs no RPC. The two limits are operational tuning parameters; what this document fixes is the two-layer structure. Well-capitalized sub-solvers get higher throughput, which is consistent with the collateral-gated permission model.

The reject-early pipeline, all on the request path:

| # | Stage | Where |
|---|---|---|
| 1 | IP filter | edge (CDN), with a loose in-app backstop |
| 2 | Parse + signature verification (`ecrecover` for EOAs; `isValidSignature` for contracts) | request path |
| 3 | Expiry-window check | request path |
| 4 | Signer rate limit | request path |
| 5 | Cached escrow floor gate (submission only) | request path |
| 6 | Authoritative escrow balance check (RPC) | request path |
| 7 | Gatekeeping + simulation | request path |

Stage 1 sits at the edge because a request rejected there costs no socket, no `ecrecover`, and no connection-pool slot. That depends on the origin being unreachable except through the CDN; otherwise the forwarded client-IP header is attacker-controlled and anything keyed on it is poisoned. The in-app backstop defends against that misconfiguration, not against an attacker who beat the edge.

**Two listeners, one process.** A public port serves `/proposals`; a firewalled internal port serves `/solve` and `/notify`. They never share a socket, because their trust boundaries are opposite: the proposal API must be internet-reachable, while a `/solve` response is the full standing proposal book for an auction — amounts, routes, and signatures, all MEV-relevant. Origin is enforced by network topology rather than path obscurity; an optional bearer token on `/solve` is defense in depth, not a replacement. The split also prevents public traffic from starving the latency-critical path.

**Persistence is Postgres, with a live table and a permanent log.** The `proposals` table holds only submitted proposals awaiting outcome — rows are deleted on terminal state. The permanent `proposals_log` records submitted proposals through a database trigger and rejected or unselected proposals through direct writes. Late outcomes can update log rows. The append-only `audit_events` table holds what *happened*, written behind an unbounded channel by a separate task, and is the dispute evidence for Track B claims that arrive up to three months later. Emission is in the store by construction, so a new mutation path cannot forget to leave evidence. The service refuses to start without a reachable database and applied migrations, retries forever during a runtime outage, and drains the queue on shutdown. There is no deletion path for the audit log.

The write-behind leaves a small crash window: an audit event is emitted only after its proposal write commits, so a crash between the two leaves a durable state change with no matching event. Closing it would couple every store write to the audit codec and remove the writer's retry isolation. Accepted, at one event per crash.

## Proposal lifecycle

### States

The current service uses `candidate` for a validated proposal awaiting selection
in memory and `submitted` for a selected proposal persisted before `/solve`
returns it. There is no separate `executing` status: `settlementStarted` is
retained as durable settlement-attempt evidence and leaves `submitted` unchanged.

```mermaid
stateDiagram-v2
    [*] --> Candidate: validation passes
    Candidate --> Submitted: selected by /solve
    Candidate --> Cancelled: DELETE or auction closes
    [*] --> Rejected: validation fails
    [*] --> SimFailed: simulation reverts
    Submitted --> Settled: driver success with transaction
    Submitted --> SettleFailed: driver revert or cancelled
    Submitted --> Lost: expired, fail, or outcome timeout
    Lost --> Settled: late success with transaction
    Lost --> SettleFailed: late revert or cancelled
    SettleFailed --> Settled: DriverCancelled corrected by confirmed success
    SettleFailed --> SettleFailed: DriverCancelled corrected by confirmed revert
```

All states except `candidate` and `submitted` are terminal for bidding. Owner reads
fall back to the permanent `proposals_log` after the live row is removed. A
late attributable notification can correct an unknown loss or driver cancellation;
it cannot overwrite a confirmed contradictory chain outcome.

| From | To | Trigger and reason |
|---|---|---|
| `candidate` | `submitted` | Selected by `/solve`; persist attribution before returning the solution. |
| `submitted` | `submitted` | Driver `settlementStarted`; record start evidence only. |
| `submitted` | `settled` | Driver `success` with a transaction hash. |
| `submitted`, `lost` | `settleFailed` | Attributable driver `cancelled`; reason `DriverCancelled`. Replace stale loss reasons, including `UnknownOutput` and `SolverOutbid`. |
| `submitted`, `lost` | `settleFailed` | Driver `revert` with a transaction hash; reason `SettlementReverted`. |
| `submitted` | `lost` | Driver `expired` or `fail`; reason `UnknownOutput`. |
| `submitted` | `lost` | Outcome observation window elapsed; `SolverOutbid` if an external fill is observed, otherwise `UnknownOutput`. |
| `lost` | `settled` | Late driver `success` with a transaction hash; clear the loss reason. |
| `settleFailed` / `DriverCancelled` | `settled` or `settleFailed` / `SettlementReverted` | Late confirmed success or revert; preserve any existing penalty hash and financial reconciliation. |
| `settleFailed` / `SettlementReverted` | `settleFailed` / `SettlementReverted` | The revert escrow debit lands; record `penaltyTxHash` without changing the outcome status. |

`penalized` is a legacy response status. Current debit writers preserve the settlement outcome status and record the escrow debit in `penaltyTxHash`.

**Penalty eligibility requires evidence.** `settlementTxHash` identifies a confirmed settlement transaction. `penaltyTxHash` identifies an escrow debit. A driver cancellation supplies no cancellation transaction hash.

Charge non-settlement only when durable start and abandonment notifications match the same auction and solution. Either arrival order is valid. The charge is the frozen `c_l` plus the [cancellation gas allowance](#track-a). A timeout or competitive loss alone is not chargeable. Revert debits require `SettlementReverted`, or a legacy null reason with a settlement hash. Never apply the revert debit to `DriverCancelled`.

A late confirmed outcome cancels an unsigned abandonment debit. If the debit is already signed or landed, preserve its evidence and require manual reconciliation. Do not issue a second debit or an automatic refund. Keep existing penalty hashes through corrections. Duplicate notifications have no extra effect; historical rows remain unchanged.

Selected proposals survive auction closure. A success cancels the same sub-solver's remaining live proposals for the order.

**Candidates remain in memory until selection.** BYOS allocates an ID before returning acceptance. A restart loses candidates; sub-solvers must resubmit them.

**Selection records the outcome.** `/solve` inserts selected candidates into `proposals` and writes unselected candidates to `proposals_log` before returning. Unselected candidates receive `SubsolverOutbid` or `AuctionClosed`.

**Terminal outcomes stay in the log.** A database trigger copies submitted proposals and their final state to `proposals_log` before deletion from `proposals`. `GET /proposal/{id}` checks memory, the live table, then the log.

Transitions are compare-and-swap. Zero rows affected means the caller's verdict was stale, because a notification or outcome worker won the race.

### Rejection reference

Every reason a proposal stops competing, grouped by when it happens:

**At submission (synchronous, immediate 4xx)**

| Reason | Meaning |
|---|---|
| Invalid signature | Malformed signature hex or recovery failure |
| Proposal expired | `validUntil` is already in the past |
| Lifetime exceeded | `validUntil` is more than 5 minutes in the future (configurable) |
| Rate limited | IP or signer rate limit exceeded |
| Insufficient escrow (floor gate) | The signer's cached balance is known to be below the minimum collateral. Applies to proposal submission only. Read from cache, never RPC; an address BYOS has not seen before is admitted at the lowest rate tier instead |

**At validation (inline on the request path)**

| Reason | Meaning |
|---|---|
| Insufficient escrow | Balance below the flat minimum, or post-simulation exposure above available collateral (see collateral gates) |
| Order not found | Order UID not in the current auction |
| Unsupported order | Non-ERC20 balance flavors, bridging orders, or partially fillable orders |
| Amount mismatch | Proposal amounts don't match the order |
| Proposed slippage outrange | Gap between `minBuyAmount` and `quoteBuyAmount` exceeds the configured bps or native-token cap (sell orders only) |
| Unprofitable | Score (`surplus - gas`) is zero or negative on first simulation |
| Simulation failed | The full settlement simulation reverted — terminal |
| `TrampolineNotFinalized` | The instance is absent from finalized chain state; deploy and retry after finality |
| Simulation missing Executed event | Simulation succeeded but the Trampoline did not emit an `Executed` event — terminal |

**At auction close**

| Reason | Meaning |
|---|---|
| `SubsolverOutbid` | Another sub-solver was selected for this order at `/solve` time |
| `AuctionClosed` | The auction ended and this candidate was not selected |
| `Cancelled` | Sub-solver sent a signed `DELETE` |

**Post-submission (recorded as `Lost` with sub-reason)**

| Reason | Meaning |
|---|---|
| `SolverOutbid` | On-chain `Trade` event found for the order in the outcome window — an external solver (or another BYOS solution) settled the order |
| `UnknownOutput` | No `Trade` event found; the solution was dropped, abandoned, or the order was cancelled |

**By lifecycle (not a rejection)**

| State | Cause |
|---|---|
| Settled | The proposal won an auction and settled on-chain |
| Settle failed | Driver cancelled (`DriverCancelled`) or settlement reverted (`SettlementReverted`); financial eligibility is independent of status |

Simulation failures are free. Evidence-backed abandonment and on-chain failures follow the existing penalty policy.

### Settlement outcomes

Outcomes come from the stock CoW driver's `/notify` protocol and from a background outcome worker.

**Driver notifications (`/notify`):**

| Notification | Effect |
|---|---|
| `settlementStarted` | Retain durable start evidence; `submitted` stays unchanged. |
| `success { transaction }` | `submitted`, `lost`, or `DriverCancelled` to `settled`. |
| `revert { transaction }` | `submitted`, `lost`, or `DriverCancelled` to `settleFailed` / `SettlementReverted`; existing revert policy. |
| `cancelled` | `submitted` or `lost` to `settleFailed` / `DriverCancelled`; no transaction hash implied. |
| `expired`, `fail` | `submitted` to `lost`; existing non-settlement policy still requires matching start and abandonment evidence. |
| Pre-submission kinds | No transition; recorded as audit evidence. |

**Outcome worker:**

A background job runs every `OUTCOME_WORKER_INTERVAL_SECS` (default 60s). It finds `submitted` proposals that have been waiting longer than a fixed window (~2 minutes) and checks whether their order appeared in a recent `Settlement.Trade` event on-chain:

- Trade event found → `Lost/SolverOutbid`
- No trade event → `Lost/UnknownOutput`

The worker records `lost` in the permanent log and deletes the live row. A late driver outcome can correct this provisional result.

**Attribution:** `/solve` uses the proposal ID as `solutionId`. `/notify` checks `proposals` first, then `proposals_log`. Notification IDs are optional on the wire. An outcome that cannot be matched to a proposal requires an operator alert.

The driver knows the transaction hash and whether it reverted, but not what it cost. BYOS makes one `eth_getTransactionReceipt` call on a reverted hash to read the real gas used and gas price. That read is how the debit amount is obtained, not a double-check.

### Simulation

Simulate orders with `flashloanHint` through
`FlashLoanRouter.flashLoanAndSettle()`. Preserve the settlement calldata and order
hooks. Borrowing, settlement, and repayment must all succeed. Use the full outer
call gas for scoring and collateral checks.

At startup, read `FlashLoanRouter[chainId].address` from
[`networks.json`](https://github.com/cowprotocol/flash-loan-router/blob/main/networks.json).
If the lookup fails, is invalid, or exceeds five seconds, use
`0x9da8b48441583a2b93e2ef8213aad0ec0b392c69`. Set `FLASH_LOAN_ROUTER` to override
this address. Configure the driver with the same router. Before rollout, verify
that the router is deployed and that the real submitter and router have solver
authorization; the simulation's authenticator override does not check this.

General Atomic Bundles (`wrappers` with `wrappedSettle`) are unsupported. Reject
orders with any wrapper as `UnsupportedOrder`, including optional wrappers, and
exclude them from selection.

Simulate the real order with `eth_simulateV1`. If the RPC does not support it or returns a qualifying provider error, use `debug_traceCall` with `callTracer` and logs. Ordinary orders call `GPv2Settlement.settle()` directly. Flash loan orders wrap that call through the router described above. Use the matching `Executed` event from the expected Trampoline. For traces, use only logs from successful call paths. See the [simulation ADR](https://github.com/bleu/byos-service-ts/blob/main/docs/adr/0012-simulation.md).

```
eth_simulateV1 blockStateCalls[0]:
  calls[0]:
    from: 0x1111...1111 (dummy submitter)
    to:   GPv2Settlement
    data: settle(
            tokens         = [sellToken, buyToken],
            clearingPrices = [proposal.quoteBuyAmount, proposal.sellAmount],
            trades         = [the real order: fields and signature from the orderbook],
            interactions   = [[], [sellToken.transfer(trampoline, sellAmount),
                                   trampoline.execute(...)], []]
          )
  stateOverrides:
    authenticator -> code: AnyoneAuthenticator
    escrow        -> stateDiff: { slot(hasRole(SUBMITTER_ROLE, dummy)) = true }
```

Because the order is real, the user has genuinely approved the vault relayer and holds the sell tokens. No balance faking, no allowance faking, no per-token storage-slot detection. Everything runs at real addresses, so the delivery and floor-check semantics behave exactly as in production and GPv2's own checks — order signature, limit price, `validTo`, filled amount — come along for free. The two overrides stand in only for permissions the dummy sender lacks, and both become unnecessary once a production submitter address holds the role on-chain.

The simulation does not model three calldata words: the encoder fixes the executed amount at the full order amount and the clearing prices at the raw proposal amounts, while the real transaction subtracts the gas cut and substitutes the driver's own per-trade prices, then applies protocol fees. The gas is the same — same tokens, same interactions, same trade, same storage touched — and the divergence is one-directional, since the real transaction pays the user less than the simulated one, never more. A proposal that simulates successfully therefore cannot fail the settlement's limit check because of the cut.

**simulationBuyAmount and the effective clearing price.** `eth_simulateV1` returns the logs emitted during simulation. The Trampoline emits `Executed(_orderUidHash, _delta, _floor, _ceiling, _gasUsed)` where `_delta` is the actual buy-token amount the route delivered to the settlement. This value is stored as `simulationBuyAmount` on the proposal. At `/solve` time, the effective clearing price is:

```
effectiveBuyAmount = min(simulationBuyAmount, quoteBuyAmount)
```

If the route delivered less than `quoteBuyAmount` during simulation, the clearing price is corrected downward so the settlement is never sent with an inflated bid. If `simulationBuyAmount` is unavailable (pre-feature proposal or rejection before simulation), the clearing price falls back to `quoteBuyAmount`.

A missing `Executed` event rejects the proposal with `SimulationMissingExecutedEvent` (terminal).

**Pre-simulation gap check.** Before dispatching simulation, a cheap check rejects proposals where `minBuyAmount` is too far below `quoteBuyAmount` on sell orders (see [`#slippage-protection`](#slippage-protection)). This is a pre-filter: it prevents proposals with implausibly wide slippage from consuming an RPC slot.

Order data is fetched once from the CoW orderbook and cached for the process lifetime, since orders are immutable after placement. An off-chain soft-cancel is invisible to the service; the proposal's own `validUntil` bounds the window and the driver re-validates at settlement time, so nothing wrong can land on-chain.

Before simulating, the order and proposal pair must pass a cheap envelope check with no RPC:

- No bridging orders.
- No same-asset orders (`NoSameAssetOrders`), including hook orders. Compare token addresses case-insensitively and normalize the native marker to the chain's wrapped native token in either direction. Reject before price requirements and simulation.
- `erc20` balance flavors only; external and internal balance orders are rejected.
- Amounts consistent with the order kind:
  - **Sell order (fill-or-kill):** `proposal.sellAmount == order.sellAmount`. The buy-amount envelope enforces `order.buyAmount <= proposal.minBuyAmount <= proposal.quoteBuyAmount`, and `proposal.quoteBuyAmount` must beat the order's limit price.
  - **Buy order (fill-or-kill):** `proposal.minBuyAmount == proposal.quoteBuyAmount == order.buyAmount`. A buy-order proposal where `minBuyAmount != quoteBuyAmount` is hard-rejected — loose slippage does not apply to buy orders ([`#order-flow`](#order-flow)).
  - **Partially fillable (sell):** `0 < proposal.sellAmount <= order.sellAmount`. The limit-price check and the `order.buyAmount <= minBuyAmount <= quoteBuyAmount` constraint apply against proportionally scaled amounts.
  - **Partially fillable (buy):** `proposal.minBuyAmount == proposal.quoteBuyAmount`. The limit-price check applies against scaled amounts.

All four signature schemes are supported, since the scheme is encoded in the trade flags and GPv2 verifies it for real during simulation. Sell and buy orders are both supported, including native-ETH buys. Order hooks are included in the simulation for accurate gas, using the order's pre-encoded interactions from the orderbook; the `/solve` response does not include hooks, because the driver appends the order's own hooks itself.

**A revert is terminal on the first occurrence.** No strikes, no retry. A proposal that reverted once is not offered to `/solve` — if it won and then reverted on-chain, the sub-solver takes a Track A penalty.

**The profitability gate runs once, at submission time (inline on `POST /proposals`).** A score of zero or less rejects as unprofitable. Since proposals are validated exactly once, there is no concept of re-validation or re-simulation.

**Proposal lifetime is capped at ingestion.** `validUntil` more than the configured maximum in the future is rejected, which limits how long a signed route remains valid. Sub-solvers already run polling loops, and a route priced longer ago than that is stale anyway. The order's own `validTo` needs no separate handling: once the order expires or fills, simulation reverts and first-revert-terminal rejects at submission.

The driver checks the encoded settlement again before submission.

### Slippage protection

Two controls prevent a sub-solver from submitting a route that delivers fewer buy tokens than `quoteBuyAmount`.

**Clearing price correction.** Simulation captures `Executed._delta` from the Trampoline event (`simulationBuyAmount`). The effective clearing price sent to the driver is `min(simulationBuyAmount, quoteBuyAmount)`. Under-delivery is corrected before the bid is submitted.

**Gap check.** Before simulation, the validator rejects sell-order proposals whose `minBuyAmount`/`quoteBuyAmount` spread exceeds either cap:

```
gap = quoteBuyAmount − minBuyAmount

bps cap:    gap × 10_000 > quoteBuyAmount × MAX_PROPOSAL_SLIPPAGE_BPS
native cap: gap × nativePrice > MAX_PROPOSAL_SLIPPAGE_NATIVE × 10^18
```

`nativePrice` is the buy token's native-token price from the CoW orderbook. A missing price is a hard rejection. Buy orders are exempt — the envelope enforces `minBuyAmount == quoteBuyAmount`.

| Variable | Default | Meaning |
|---|---|---|
| `MAX_PROPOSAL_SLIPPAGE_BPS` | `0` | Max gap as basis points of `quoteBuyAmount` |
| `MAX_PROPOSAL_SLIPPAGE_NATIVE` | `0` | Max gap in native-token wei |

V1 requires both limits to be zero. A nonzero value stops startup with a configuration error. Keep the gap-check and delivery-accounting code for future use, but new proposals must sign equal floor and quote amounts. Selection must also exclude loose candidates retained across cutover. Before enabling the feature later, review delivery-gap collateral exposure again.

## Solver engine

BYOS is the **solver engine** half of a standard CoW driver and solver pair. The driver — unmodified, run by CoW — handles encoding, gas simulation, scoring, and submission. The engine's job is narrower: answer `/solve` with candidate solutions from the proposal store.

### Single-order solutions

Each proposal and solution contains one order from one sub-solver. `/solve` selects at most one proposal per order. The solution ID is the proposal ID; outcomes apply to that proposal. Driver-side solution merging is disabled.

### Scoring

`score = surplus - gas`, in native-token units. Gas profitability is mandatory at validation and selection. `USE_GAS_PROFITABILITY=false` is no longer supported.

- **Surplus** is the improvement beyond the order's limit price — extra buy tokens on a sell order, sell tokens kept back on a buy order — converted at the auction's reference price.
- **Gas** is `estimatedGas + 30_000`, times the auction's effective gas price. `estimatedGas` replaces the simulated execute-body gas with the signed execution allowance while retaining the raw transaction simulation and its expected refunds. See [signed execution gas budget](#signed-execution-gas-budget). The separate 30k buffer covers outside-body variance and driver encoding differences.

**There is no fee term.** CoW's score is surplus plus protocol fees and nothing else; gas never appears as a subtraction there. It reaches the score only because a solver declares gas as its own fee, which lowers what the user receives, which lowers surplus. The protocol fee then cancels out of any ranking — it is carved out of surplus and added straight back — so `score = route surplus − our own cut`. Once the cut equals the gas cost ([`#gas`](#gas)), `surplus − gas` is the score the autopilot will compute for the bid.

**BYOS does not estimate protocol fees either.** The driver applies them itself, then encodes and simulates before bidding; a solution that cannot absorb the fee fails that simulation and is dropped, which costs the round but produces no revert, no penalty, and no escrow debit. It is also impossible to estimate before `/solve`, since fee policies are built per auction by the autopilot and delivered only in the `/solve` payload.

BYOS's score is a **pre-ranking**: it decides which proposals deserve the driver's encoding budget. The driver re-scores after encoding and simulation. Returning everything and letting the driver decide was rejected, because each solution costs a gas simulation and flooding the encoding budget with obviously worse proposals risks the deadline.

### Selection

BYOS returns up to one bid per order UID. Selection uses cached auction inputs and a Postgres collateral check. Selection performs no RPC or simulation.

1. Expiry: `validUntil > now`.
2. Order liveness: the order UID is present in the auction.
3. Exclude same-asset orders, including cached candidates.
4. Amount matching against the auction's order state.
5. Score rank by `surplus - gas`, using cached gas and the auction's prices.
6. Gas cut sizing; drop the proposal if taking the cut would breach the user's signed limit.
7. Select the highest-scoring proposal per order UID whose sub-solver has enough remaining collateral.

Only positive scores are eligible. If a candidate lacks collateral, consider the next ranked candidate for that order. Quote requests do not commit collateral.

**Amount matching is strict, with no clamping.** Fill-or-kill proposals must satisfy the order's limit price using `effectiveBuyAmount` (which is `min(simulationBuyAmount, quoteBuyAmount)`); partially fillable proposals must not exceed the remaining fillable amount. Scoring and clearing prices also use `effectiveBuyAmount`, not the raw `quoteBuyAmount`. BYOS never adapts proposal amounts, because the sub-solver computed a route for specific amounts and changing them would invalidate it. Sub-solvers resubmit through their polling loops when order state moves.

**EBBO baseline is not re-checked at `/solve`.** The ingestion-time check is the primary gatekeeping layer, and re-running it on the hot path would add a price lookup for marginal safety.

Because BYOS returns one proposal per order, there is no fallback if the selected proposal fails the driver's post-encoding re-simulation; BYOS loses that order for that round. Accepted — the divergence between BYOS's cached-gas score and the driver's fresh one is marginal, and sub-solvers resubmit naturally.

### Settlement crafting

Each selected proposal becomes exactly two intra-settlement interactions:

1. `sellToken.transfer(trampoline, sellAmount)` — BYOS-authored. Pushes trade capital from `GPv2Settlement` into the instance. The Trampoline cannot reach settlement funds itself, so this is mandatory.
2. `trampoline.execute(proposal, interactions, signature)` — runs the signed route inside the sandbox. Everything inside that call is contract behaviour ([`#trampoline`](#trampoline)). Both trade token addresses are signed proposal fields (bound into the EIP-712 struct hash), preventing a signature from being reused with an unrelated token pair.

The engine computes the CREATE2 address from the verified sub-solver address and ABI-encodes both calls. That is keccak256 and ABI encoding — pure local computation, no RPC on the hot path.

The driver's `SolutionMerging` is set to **`Forbidden`**, because the driver merges blindly by token pair with no sub-solver awareness and would otherwise silently break the one-sub-solver-per-settlement rule.

### Solution shape

| Field | Value |
|---|---|
| `id` | the proposal's own `id` (allocated at `POST /proposals` time); used directly as the `solutionId` so `/notify` can attribute by lookup without a join table |
| `prices` | cross-multiplied from `quoteBuyAmount` and `sellAmount`; unaffected by the cut, which is a declared fee rather than a price shade |
| `trades` | exactly one fulfillment |
| `trades[0].fee` | the gas cut, in sell-token atoms — never absent |
| `trades[0].executed_amount` | sell order: `order.sellAmount - fee`. Buy order: `order.buyAmount` |
| `interactions` | the two custom entries above, not internalized |
| `pre_interactions`, `post_interactions`, `wrappers` | empty; the driver appends the order's own hooks |
| `gas` | raw simulated transaction gas plus the 30k buffer; separate from the signed-allowance gas cut |
| `flashloans` | omitted; the driver copies hints for fulfilled orders into the final transaction |

The fee field is never absent because **every real order is limit class**: order validation assigns `Limit` when the signed `feeAmount` is zero, and every order has signed zero since the 2023 fee-model change. A fulfillment accepts a static fee only for market-class orders, so a missing fee is rejected on every order BYOS bids — and DTO conversion collects into a result, so one invalid trade discards *every* solution in the response. Quote requests invert this, since the driver's synthetic quote order is market class; that path is unreachable today but is a trap for anyone adding quoting deliberately.

## Gas

There is no fee logic on-chain in CoW. A fee is a **price wedge**: the solver pays the user slightly less than the trade produced, the difference stays in `GPv2Settlement`'s balance, and once a week the protocol computes off-chain who owes what and settles up.

| Fee | Covers | Who receives it | Who sets it |
|---|---|---|---|
| Network fee | gas of the settlement | the solver, via the weekly payout in native token | the solver's own cut; the protocol does **not** reimburse gas |
| Protocol fee | CoW DAO revenue | CoW DAO | fee policies attached per order by the autopilot |
| Partner fee | integrator revenue | the partner | declared in the order's appData, capped by the protocol |

Full mechanics, with worked numbers for both order kinds, are in [`reference/cow-fee-collection`](reference/cow-fee-collection).

### The gas cut

**BYOS charges exactly the gas the settlement is estimated to cost, in sell-token units, always on.** No multiplier, no configuration knob. It is *declared* as the fulfillment's fee while the route still carries the full sell amount.

Declaring and routing less are separable, and only the first is available: the sub-solver signed for the full `sellAmount`. The wedge lands anyway, because the driver rebuilds clearing prices from the declared execution, so the user receives proportionally less and the difference stays in the settlement's buffers. Nothing reimburses gas — what returns weekly is money BYOS declined to pass on. Using the fee field rather than shading prices keeps `encode_settle` producing the transaction that was simulated, and books the cut as a declared solver fee instead of as slippage.

**The limit check belongs to BYOS, because the price does.** A proposal is skipped when the cut would drop the user below what they signed for. This check needs no fee policies, and it can reject a proposal the score accepts: the score converts surplus at the auction's price while the limit is enforced on the route's own amounts, so a stale price makes the two disagree.

**The cut prices the signed allowance plus the 30k buffer.** Unused allowance is not rebated; extra discretionary revenue padding is not added. A larger cut lowers BYOS's score, which lowers CIP-85 consistency rewards; those come from a shared bucket allocated by closeness to the winner, so BYOS does not recapture what it adds to that bucket. Revenue margin above gas recovery is deliberately left open. BYOS retains 100% of CoW rewards earned under its bonded solver address; pass-through to sub-solvers is out of scope for v1.

The cut recovers gas **approximately, not exactly**. It is sized from the auction's native price, while the weekly payout converts at an average observed over roughly an hour around the trade. Padding to cover the gap costs more in consistency rewards than it recovers, so the gap is accepted and monitored through CoW's per-solver dashboard of gas paid against gas collected.

Say "gas cut", not "fee". The order's signed `feeAmount` is a different field, zero on every live order. CoW's protocol fee and network fee are applied by the driver. The percentage-of-`sellAmount` "BYOS fee" of early drafts never shipped: it took the cut by routing less than the user sold, which a fixed signed route does not allow.

### What this means for a sub-solver

Amounts in a proposal are **raw pre-fee route amounts**, the same convention a solver engine uses toward its driver. The driver's wedge is created after those amounts, so it lands in `GPv2Settlement`, never in the instance.

Two consequences follow. First, gatekeeping must ensure each proposal leaves room for the gas cut *and* the driver's fee shift above the user's limit price — a sub-solver quoting exactly at the limit produces an infeasible solution. Second, on-chain `settle()` calldata deviates from the signed raw tuples by exactly the driver's fee transform, which is deterministic because policies are public per auction, so a dispute must apply that transform to the signed tuples before comparing.

CIP-74 caps a solver's per-auction reward at a share of the protocol fees its solutions collected, so a settlement collecting no protocol fee earns nothing while BYOS still pays gas. That is why the gas cut is always on.

## Penalties

When CoW imposes a cost on BYOS, BYOS must attribute it to the responsible sub-solver and recover it from escrow — without being able to fabricate a penalty against an honest one.

CoW's own framework has four enforcement layers ([`reference/cow-solver-slashing-policy`](reference/cow-solver-slashing-policy)), and BYOS maps onto them rather than replicating them:

1. **Smart contract** (limit price reverts, allowlist) — architecturally prevented by the Trampoline; sub-solvers never call `settle`.
2. **Automated off-chain** (participation guards, banning) — subsumed by gatekeeping, Track A debits, and the collateral gate. No separate replication.
3. **DAO governance** (EBBO, score inflation, surplus shifts, overbidding, hooks, catch-all) — only EBBO/unfair pricing and the catch-all apply to sub-solvers. Score inflation, illegal buffer usage, surplus shifting, and overbidding are either architecturally prevented or are BYOS's own responsibility, since BYOS controls score construction, buffer access, and settlement composition.
4. **Economic penalties** (reward formula, `c_l` cap) — mirrored by the Track A `gas + c_l` debit. Sub-solvers receive no rewards in v1, so the escrow debit is the only lever.

### The schedule

| Scenario | Track | Amount | Timing | Dispute | Arbiter |
|---|---|---|---|---|---|
| Settlement reverts on-chain | A | `gas + c_l` | buffered collection | 72h | BYOS |
| Settlement misses block deadline without a mined settlement | A (non-settlement) | `c_l + 25,000 × auctionGasPrice` | buffered collection | 72h | BYOS |
| Confirmed abandonment after submission started | A (non-settlement) | `c_l + 25,000 × auctionGasPrice` | buffered collection | 72h | BYOS |
| EBBO / unfair pricing | B | CoW certificate amount | freeze on receipt | 36h | CoW core team |
| Catch-all malicious behavior | B | CoW-determined amount | freeze on receipt | 36h | CoW core team |

Track A and Track B penalties for the same settlement **stack**. There is no crediting of one against the other: if a settlement causes both a revert and an EBBO ruling, the sub-solver pays both, because the proposal caused both problems.

`c_l` follows the deployment policy below and is frozen with auction attribution, rather than recomputed at debit time.

**Minimum escrow balance** is a flat floor; the separate cumulative collateral gate covers estimated pricing gas and penalty exposure as described below.

**On shortfall**, record requested liability, actual collection and the recorded collection shortfall separately. A confirmed partial or zero collection closes that collection and requests the global pause described above. The shortfall is historical unrecovered liability, not outstanding debt against later deposits. It need not equal cash spent because the requested liability can include a penalty component. A sub-solver with zero collateral is ineligible; a funded address can bid under ordinary collateral checks even while Escrow is paused or the address is frozen. Manual recipient recovery remains subject to the [traced collateral cap](#collateral-transfers).

Deployments adopt this collateral policy through an announced service and database migration. Announce the parameters before accepting proposals. Keep historical charges unchanged. Later policy changes also require an announced migration. The escrow contract remains immutable.

### Penalty accumulation and collection

Computed revert and evidence-backed non-settlement penalties accumulate in one off-chain penalty ledger per sub-solver. Preserve each source's immutable amount, gas-price/cap snapshots and evidence. Delivery slippage is accounted separately and does not offset penalty liabilities.

Collect the full outstanding penalty balance when it reaches or exceeds `MIN_COLLATERAL / 5`. Collect below that threshold when pending penalties reduce available collateral below `MIN_COLLATERAL`. Do not collect solely because a liability is old. Pending liabilities remain reserved while collection is pending or needs reconciliation.

Batch membership and amount must commit atomically. Record each financial source once. Late outcomes cancel unsigned invalid abandonment sources; conflicts with reserved nonces or signed transactions require reconciliation. Do not construct a second charge while an earlier outcome is uncertain. Preserve existing signed operations and amounts during cutover.

A confirmed reverted escrow debit is not automatically retried or replaced. Persist its transaction hash, block number, block timestamp, calldata, from and to for manual review and Slack reporting. A failed or uncertain debit alone does not trigger a pause. Recover pending/unknown broadcasts with their original bytes, within the existing retry budget. Pause recovery also preserves original bytes; a confirmed reverted pause needs manual reconciliation. Never automatically unpause.

### Collateral gates and deployment penalty cap

The TypeScript service uses a deployment policy inspired by CIP-87:

```
sellValueNative = floor(sellAmount * sellTokenNativePrice / 10^18)
c_l = min(floor(sellValueNative * COLLATERAL_RATIO_BPS / 10_000), MIN_COLLATERAL)
```

`COLLATERAL_RATIO_BPS` defaults to 4 integer basis points. `MIN_COLLATERAL`
defaults to 10^16 native-token wei and serves as both the minimum escrow floor
and absolute per-proposal cap. This is a BYOS deployment policy, not an exact
implementation of CoW's current cap calculation: pair-specific/fractional
factors, buy-side valuation, and a dynamic USD bound remain deferred.

Gate 1 requires `effectiveBalance >= MIN_COLLATERAL` before simulation. Gate 2
runs after simulation and requires:

```
currentExposure + sum(submitted sibling exposures)
    <= effectiveBalance - max(outstandingBufferBalance, 0) - pendingPenaltyBalance
exposure = c_l + (estimatedGas + 30_000) * gasPrice
```

When pending penalties are positive, adjusted collateral must also remain at least `MIN_COLLATERAL`. Include eligible abandonment evidence and legacy pending operations before their ledger handoff; do not create a reservation gap. Recorded collection changes the shared balance-cache revision, and candidates validated before collection must be resubmitted.

Equality passes. Count the current candidate once, using its estimated pricing gas plus the buffer.
Include submitted proposals for the same sub-solver and estimated exposure for
confirmed reverts whose actual penalty has yet to be recorded. Other in-memory
candidates are excluded. Historical submitted proposals with NULL estimatedGas retain their prior raw simulated-gas reserve, without the new buffer. If they have no raw gas estimate, reserve 200,000 gas;
if it has no price, reserve the absolute cap. Negative buffer credits offset
shortfalls but cannot cover gas or penalties.

Validation stays concurrent. Accepted candidates can represent more exposure than
escrow can cover. Before returning an auction bid, `/solve` checks available
collateral and writes the submitted proposal in one Postgres transaction under
a per-sub-solver advisory lock shared by all replicas. Use the cached effective
balance for the current collection revision and the auction's cap and gas price
for the new bid. Submitted bids are counted using their stored cap and auction
gas price when present. If the transaction fails, skip that order. A bid is
eligible for the response only after its insert commits.

Store each solution's cap with its auction attribution before returning the bid.
Revert and non-settlement charges use this frozen cap. Later prices and auctions
do not change the charge. Keep validation prices separate from auction evidence.
Revert handling uses the absolute cap for legacy rows without a cap snapshot. Non-settlement attempts missing a cap or valid auction gas-price snapshot require reconciliation. Retain unresolved
penalty evidence, including signed debits that await recovery.

### Track A

Routine, fast, provable.

| Stage | Actor | What happens | Timing |
|---|---|---|---|
| Trigger | chain | settlement reverts, misses its deadline, or BYOS abandons it after winning | T₀ |
| Accumulate and collect | BYOS | record the source liability, then request the exact batch total with `debit` | threshold or low-collateral trigger |
| Dispute | sub-solver | 72h window on narrow grounds: wrong attribution, missing required failure evidence, or an amount exceeding the applicable formula | 72h |
| Resolution | BYOS | reviews and decides, unilaterally | after the window |

Track A is BYOS-unilateral. For mined reverts, the inputs are on-chain verifiable: the receipt, the gas cost, and the Trampoline CREATE2 address that identifies the sub-solver.

**Non-settlement requires matching driver evidence.** Retain `settlementStarted` and a `cancelled`, `expired`, or `fail` notification for the same auction and solution. Charge once. See [penalty eligibility and corrections](#states). This evidence depends on BYOS's internal records, an accepted trust assumption.

**Cancellation gas allowance.** A non-settlement debit is the frozen `c_l` plus `25,000 × auctionGasPrice`. `auctionGasPrice` is the bid's auction `effectiveGasPrice`, in wei per gas. The allowance approximates the driver's cancellation self-transfer cost; it does not need a mined cancellation receipt. Freeze the gas price, the cap, and the amount when the settlement attempt is first recorded. If a snapshot is missing or malformed, reconcile manually; do not use a later price. Success or revert evidence replaces an unsigned abandonment charge.

**Infra failures are excluded.** A settlement that reverts because of BYOS's own orchestration — a trampoline missing after a deposit-transaction reorg, for instance — is BYOS's cost. The engine must distinguish "sub-solver route reverted" from "BYOS orchestration failed" before debiting.

### Post-settlement buffer accounting

Observe delivery for every successful settlement, including equal floor/quote proposals. V1 enforces equal signed amounts, so delivery below the quote should fail the floor check. Keep negative-slippage observation and the existing delivery accounting mechanisms as a defensive measure and for legacy proposals. Delivery slippage is not a penalty and remains separate from the penalty ledger.

| Delivery vs ceiling | Ledger entry | Sign |
|---|---|---|
| `delta < quoteBuyAmount` | `quoteBuyAmount − delta`, converted to native token at the auction's reference price | Positive (under-delivery debit) |
| `delta == quoteBuyAmount` | No entry | — |
| `delta > quoteBuyAmount` | `delta − quoteBuyAmount`, converted to native token at the auction's reference price | Negative (over-delivery credit) |

The `delta` value is read from the `Executed` event emitted by the Trampoline in the settlement transaction receipt. The buy-token-to-native-token conversion uses the auction's reference price — the same price basis CoW uses to evaluate BYOS's solution quality. The buy token's reference price is frozen at `/solve` selection and retained in `proposals_log` for the penalty job.

**Buffer accounting is ledger-based with threshold clearing.** Individual entries are not debited immediately. Instead, each entry is recorded in a `buffer_entries` table with its signed native-token amount. The outstanding balance for a sub-solver is the sum of all uncleared entries — positive entries (shortfalls) and negative entries (over-deliveries) naturally offset each other. When the outstanding balance exceeds `MIN_COLLATERAL / 5`, BYOS requests the full outstanding balance from escrow in a single transaction and marks the exact batch of entries as cleared after confirmed collection. The batch closes also on a partial collection; BYOS absorbs the shortfall.

The threshold prevents gas-inefficient micro-debits on small shortfalls and gives over-deliveries a chance to offset shortfalls within the same clearing cycle. A sub-solver that consistently over-delivers accumulates credits that reduce or eliminate future buffer debits. Over-delivery credits offset future shortfalls but are never paid out — they exist solely to avoid penalizing a sub-solver whose net delivery is on target.

Retain gross positive, gross negative and net slippage totals from recorded delivery history, including cleared entries. In these totals positive means over-delivery; the existing buffer entry sign remains positive for an under-delivery liability. Preserve retained evidence after live proposal cleanup and do not invent previously discarded history. These totals do not offset revert or non-settlement penalties.

Sub-solvers can inspect their running buffer balance and `slippage` totals (`positiveAmount`, `negativeAmount`, `netAmount`, all native-token wei strings), plus the separate `pendingPenaltyBalance`, via `GET /buffer-balance` ([`#proposal-api`](#proposal-api)).

This accounting runs in the same background job as Track A debits. It processes all `Settled` proposals, including equal floor and quote. The API `threshold` reports the actual delivery collection threshold, `MIN_COLLATERAL / 5`.

### Track B

Rare, slow, a nested mirror of CoW's own process against BYOS.

```
CoW core team ──EBBO certificate──▶ BYOS ──slash claim──▶ sub-solver S
   (72h for BYOS to comply/challenge)     (36h window inside BYOS's 72h)
```

| Stage | Actor | What happens | Timing |
|---|---|---|---|
| Trigger | CoW core team | EBBO certificate against a BYOS settlement | T_c, days to 3 months post-trade |
| Identify | BYOS | maps the cited settlement to a proposal and sub-solver | T_c + minutes |
| Freeze + notify | escrow operator | `freeze(S)` blocks withdrawal; BYOS notifies S with the certificate, settlement reference, and amount | T_c + minutes |
| Challenge | S to BYOS to CoW | S supplies a refutation within 36h; BYOS relays it into its own CoW challenge | 36h |
| Resolution | CoW | upholds or overturns | within BYOS's 72h |
| Settle | BYOS + escrow | upheld: `debit(S, amount, reason)`, BYOS reimburses CoW, shortfall absorbed. Overturned: `unfreeze(S)` | after resolution |

The arbiter is the **CoW core team**, not BYOS. They already adjudicate EBBO, and routing Track B to them means BYOS cannot fabricate a certificate. Sub-solvers get the same evidence standard, challenge window, and appeal rights that CoW gives BYOS.

Track B stays out of the proposal state machine: a ruling months later is an account-level event against the sub-solver, not a transition of one proposal.

The 36h sub-solver window is tight, and sub-solvers without responsive operations may struggle. It is what remains after BYOS reserves the other 36h of its own 72h CoW window to process and relay.

If the sub-solver has withdrawn or its collateral does not cover the claim, BYOS covers the amount it cannot recover ([collateral transfers](#collateral-transfers)).

### Attribution

**One sub-solver per settlement transaction.** The per-sub-solver Trampoline CREATE2 address in the settlement calldata self-evidences which sub-solver's route ran, with no reliance on BYOS's private records. That is what makes Track A debits indisputable and Track B attribution clean.

Each solution contains one proposal.

Off-chain, notifications carry auction and solution ids. The `solutionId` in `/solve` responses is the proposal's own `id`, so attribution is a direct lookup — no join table. `/notify` checks `proposals` first, then `proposals_log` for rows already deleted by a terminal transition. The Trampoline address in calldata remains the on-chain proof, checked when debiting.

### Gatekeeping

Preventive, best-effort, and **non-exculpatory**. Before settling, BYOS validates that the proposal simulates without reverting and that the route is not obviously worse than reference AMM prices. BYOS includes the order's pre- and post-hooks in the simulation for accurate gas estimation; the driver appends them to the settlement separately ([`#solver-engine`](#solver-engine)).

Sub-solvers do not include hooks in their signed interactions — those contain only the routing calls. However, some hooks change the token balances a route depends on — withdrawing DEX liquidity before a swap, for instance — so the sub-solver must account for hook effects when computing a correct route. Passing gatekeeping does not absolve anyone: the EIP-712 signature is the sub-solver accepting responsibility for the route it signed.

Simulation failures cost the sub-solver **nothing** beyond a rate-limit slot. Only on-chain failures debit escrow. Simulation failures are not debited.

### Transparency

The Escrow's on-chain events are the public record of every penalty action. There is no additional public reporting or dashboard, because one would leak competitive intelligence about sub-solver routing quality; on-chain events are enough for a sub-solver to audit its own history. BYOS notifies the affected sub-solver privately with full evidence.

The `reason` field on `debit` carries the settlement transaction hash for a Track A revert, the order UID hash for non-settlement where no transaction exists, the claim id for Track B, and `keccak256(subSolver)` for buffer clearing debits.

## Residue

**Residue is the sub-solver's property.** Tokens remaining on its Trampoline after execution — unconsumed sell tokens, intermediate dust, prefunded inventory, or unsent output — remain reclaimable through `claimToken`/`claimTokens`. This preserves working capital for Private Market Makers. The settlement balance-delta floor still protects delivery; tokens actually sent to settlement above the floor become BYOS-owned settlement slippage.

**Sweeping is optional and signed.** `sweepToken(address token)` sends the instance's full ERC20 balance of `token` to `SETTLEMENT`. Only the instance itself can call it (`msg.sender == address(this)`); other callers revert with `Trampoline_OnlySelf`. To use it, the sub-solver signs an interaction that calls `sweepToken(token)` on its own instance, after the swap. BYOS cannot add this interaction after signing.

The function is `external` so the interaction loop can call it. An internal helper would need a sweep flag on `execute` and an extra check on every route.

The sweep uses SafeERC20. An empty balance causes no transfer and no event. A nonzero transfer emits `TokenSwept(token, amount)`; a failed transfer reverts the route. The floor check measures what settlement actually received. Native ETH is not supported.

**The sweep sends the full balance.** This includes older residue and tokens deposited after signing, so delivery can differ from simulation. Use an explicit transfer if you must keep a reserve.

**Claims cover all tokens.** Only `SUB_SOLVER` can call `claimToken` or `claimTokens`. Use `BUY_ETH_ADDRESS` for native ETH. Claim promptly: planted approvals and other live signed proposals can spend unclaimed residue.

**Deployment compatibility.** Older immutable instances do not have `sweepToken`. It needs a new deployment generation. The proposal schema does not change.

### Replica and operator transaction safety

Supported replicas share Postgres, Redis, chain, Escrow and operator account. Independent databases controlling the same Escrow/operator are unsupported. Source uniqueness, exact batch reservations and operator nonce reservations are durable across replicas and restart. Keep signed bytes before broadcast; late owners cannot construct an independent second charge.

Debit and pause transactions use the RPC gas estimate plus 50,000 gas, with a 150,000 gas floor. This covers state changes such as a permissionless accumulated-debit sweep between estimation and inclusion. It is a transaction execution limit, not an added penalty or gas-cut charge. Only actual gas used is paid. The signed route gas budget retains its separate post-execution check.

Financial audit events have stable source identities and a durable outbox. Persist collection and incident evidence before source finalization. Slack failure must not prevent a pause; completed incidents must not re-pause after manual unpause. A new shortfall can request a new pause.

Forward identified auctions at most once per ten-minute forwarding window across replicas. Reject outgoing redirects and bound request duration by the deadline and 30 seconds. Preserve independent quote requests. Older auction-state and gas-price writes cannot replace newer ones. Read shared auction state across replicas; retain the latest auction ID after cleanup. Resetting driver auction IDs needs coordinated maintenance of the Redis/database markers.
