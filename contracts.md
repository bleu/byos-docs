# Contracts reference

The on-chain component of BYOS: three contracts that hold collateral, sandbox route execution, and anchor EIP-712 proposal signatures. All are immutable — no proxies, no upgrade keys. A v2 means a new deployment.

The authoritative Solidity interfaces, NatSpec, and tests live in [`bleu/byos-contracts`](https://github.com/bleu/byos-contracts). This page is a reference summary; the [design document](design-document) is normative on semantics.

## Contract topology

```mermaid
flowchart TB
    subgraph On-chain
        E[Escrow<br/>ERC20 + AccessControl]
        F[TrampolineFactory<br/>CREATE2 deployer + frozen chain ID]
        T1[Trampoline A]
        T2[Trampoline B]
        T3[Trampoline ...]
        S[GPv2Settlement]
    end

    E -->|constructor deploys| F
    E -->|deposit triggers ensureDeployed| F
    F -->|CREATE2| T1 & T2 & T3
    S -->|calls execute| T1 & T2 & T3
    T1 & T2 & T3 -->|reads SUBMITTER_ROLE| E
    T1 & T2 & T3 -->|delivers signed output| S
```

Each sub-solver gets exactly one Trampoline instance, deployed at a deterministic CREATE2 address derived from their address. The Escrow, factory, and instance domains form one deployment generation. New generations use different instance addresses and domains; retiring an old generation requires revoking all of its Escrow submitters.

## Escrow

A per-chain, native-token **ERC20 contract** (inheriting OpenZeppelin's ERC20 + AccessControlDefaultAdminRules) holding sub-solver collateral. Tokens are minted 1:1 with deposited ETH and burned on withdrawal or debit.

**Core invariant:** `totalSupply() + accumulatedDebits == address(this).balance`

### Roles

| Role | Holder | Powers | Limits |
|---|---|---|---|
| **Owner** (DEFAULT_ADMIN_ROLE) | Multisig / Safe | Set withdrawal and transfer cooldowns, grant/revoke roles, transfer ownership (two-step), receive debited funds | — |
| **Operator** (OPERATOR_ROLE) | BYOS service EOA | `debit`, `freeze`, `unfreeze`, `pause`, `unpause` | Cannot withdraw funds, change config, or grant submitters |
| **Submitter** (SUBMITTER_ROLE) | Solver EOA + auxiliary accounts | Identified by `tx.origin` in `Trampoline.execute` | No escrow authority at all; exists only for the Trampoline gate |

A compromised operator can grief (debit falsely, freeze, pause) but cannot steal — debited funds always go to the Owner. The Owner can replace the operator immediately.

### Functions

#### Anyone

| Function | What it does |
|---|---|
| `deposit(address subSolver) payable` | Mints tokens 1:1 with ETH. Deploys the Trampoline if this is the first deposit for that address. Reverts if `msg.value == 0` or the receiver has a pending withdrawal. |
| `executeTransfer(address sender, uint256 id)` | Anyone can execute a pending request after the transfer cooldown. The request fixes the recipient and amount. Escrow deploys the recipient's Trampoline if necessary. The recipient does not need to send a transaction. |
| `withdrawDebits()` | Sweeps `accumulatedDebits` to `defaultAdmin()`. Callable by anyone (keeper-friendly). Reverts if admin renounced or nothing to sweep. |

#### Sub-solver

| Function | What it does |
|---|---|
| `requestWithdrawal()` | Requests withdrawal of the full balance and starts the withdrawal cooldown. Cancels any outgoing transfer request. `effectiveBalance` drops to zero. |
| `executeWithdrawal()` | After cooldown: burns tokens, sends ETH. Reverts if frozen, paused, cooldown not elapsed, or no balance. |
| `cancelWithdrawal()` | Aborts the request, restores `effectiveBalance`. Callable regardless of freeze/pause state. |
| `requestTransfer(address recipient, uint256 amount)` | Starts the transfer cooldown and returns a request ID. A sender can have one pending request. Balances stay unchanged and the sender's `effectiveBalance` drops to zero. |
| `cancelTransfer(uint256 id)` | The sender cancels the request without moving collateral, even during a pause or freeze. |

#### Operator

| Function | What it does |
|---|---|
| `debit(address subSolver, uint256 amount, bytes32 reason)` | Burns up to the account's balance and adds only the collected amount to `accumulatedDebits`. Can collect zero. Works during a pause, a freeze, or a pending withdrawal. |
| `freeze(address subSolver)` | Blocks `executeWithdrawal` and transfers for this address. No-op if already frozen. |
| `unfreeze(address subSolver)` | Restores withdrawal and transfer ability. No-op if not frozen. |
| `pause()` | Global emergency brake: blocks all transfers and `executeWithdrawal`. Deposits, debits, and withdrawal requests stay open. |
| `unpause()` | Restores normal operation. |

#### Owner

| Function | What it does |
|---|---|
| `setCooldownPeriod(uint256 period)` | Updates the withdrawal cooldown. |
| `setTransferCooldownPeriod(uint256 period)` | Updates the transfer cooldown for new and pending requests. |
| `grantRole / revokeRole` | Manage OPERATOR_ROLE and SUBMITTER_ROLE. |
| `beginDefaultAdminTransfer / acceptDefaultAdminTransfer` | Two-step ownership transfer (prevents address typos from bricking the contract). |

#### Views

| Function | Returns |
|---|---|
| `balanceOf(address)` | Token balance (single source of truth for escrow). |
| `effectiveBalance(address)` | 0 if the account has a pending withdrawal or outgoing transfer. Otherwise `balanceOf`. Freeze does not affect it. |
| `withdrawableBalance()` | Accumulated debit pool available to the Owner. |
| `frozen(address)` | Whether an address is frozen. |
| `cooldownPeriod()` | Withdrawal cooldown in seconds. |
| `transferCooldownPeriod()` | Transfer cooldown in seconds. |
| `transferRequest(address sender)` | Outgoing transfer request with ID, recipient, amount, and request timestamp. ID is 0 if there is no request. |
| `withdrawalRequestedAt(address)` | Request timestamp, or 0. |
| `paused()` | Global pause state. |

### Events

| Event | When |
|---|---|
| `Deposited(address subSolver, uint256 amount)` | Sub-solver's balance increased. |
| `Debited(address subSolver, uint256 amount, uint256 shortfall, bytes32 reason)` | Escrow emits one event per successful debit. `amount` is what Escrow collected and `shortfall` is what it could not collect. Their sum is the requested amount. `reason` = transaction hash (Track A revert), order UID hash (non-settlement), claim ID (Track B), or `keccak256(subSolver)` (buffer clearing). |
| `Withdrawn(address subSolver, uint256 amount)` | Sub-solver withdrew after cooldown. |
| `Frozen(address subSolver)` | Address frozen (Track B investigation). |
| `Unfrozen(address subSolver)` | Address unfrozen. |
| `WithdrawalRequested(address subSolver)` | Withdrawal intent registered. |
| `WithdrawalCancelled(address subSolver)` | Withdrawal aborted. |
| `DebitsWithdrawn(address to, uint256 amount)` | Accumulated debits swept to Owner. |
| `CooldownPeriodUpdated(uint256 oldPeriod, uint256 newPeriod)` | Withdrawal cooldown changed. |
| `TransferCooldownPeriodUpdated(uint256 oldPeriod, uint256 newPeriod)` | Transfer cooldown changed. |
| `TransferRequested(address sender, address recipient, uint256 id, uint256 amount)` | The sender requested a transfer. No tokens moved. |
| `TransferCancelled(address sender, uint256 id)` | The outgoing request was canceled. |
| `Paused(address account)` / `Unpaused(address account)` | Global pause toggled. |
| `Transfer` | Standard ERC-20 event. Escrow emits it on mint, burn, and transfer execution. |

### Transfer restrictions

| Condition | Request or execute a transfer | Deposit | Execute withdrawal |
|---|---|---|---|
| Escrow paused | blocked | allowed | blocked |
| Either transfer party frozen | blocked | allowed | blocked for the frozen account |
| Either transfer party has a pending withdrawal | blocked | blocked for the withdrawing account | allowed after withdrawal cooldown |

The sender must have enough collateral for the full amount at request and at execution. Execution requires the ID of the sender's current request.

ERC-20 `transfer`, `transferFrom`, and `approve` calls revert. Use the [key rotation steps](guides/sub-solver-integration#key-rotation) to move collateral between accounts.

### How BYOS interacts with Escrow

- **At validation** (every tick): reads `effectiveBalance(subSolver)` to gate proposal eligibility. Cached with a short TTL.
- **At Track A penalty**: calls `debit(subSolver, amount, txHash)` after a reverted settlement. Reads `eth_getTransactionReceipt` first to determine `gas used × gas price`.
- **At Track B investigation**: calls `freeze(subSolver)` on receipt of a CoW EBBO certificate. Calls `debit` if upheld, `unfreeze` if overturned.
- **At buffer clearing**: when a sub-solver's outstanding buffer balance exceeds `c_l`, calls `debit(subSolver, balance, keccak256(subSolver))`.
- **Incident response**: `pause()` → trace `Transfer` events → `freeze` tainted addresses → `unpause()` → `debit` at leisure.

## Trampoline

A per-sub-solver execution sandbox. Receives the sell token, runs the sub-solver's signed route, and enforces the `minBuyAmount` floor via a balance-delta check. The route delivers output directly or includes a signed self-call to `sweepToken`. Unswept tokens remain sub-solver-reclaimable residue; planted approvals expose only that instance's balance.

### Functions

#### Primary execution

```solidity
function execute(
    Proposal calldata _proposal,
    Interaction[] calldata _interactions,
    bytes calldata _signature
) external
```

Only callable when all gates pass:
1. `msg.sender == GPv2Settlement` — must be within a settlement context.
2. `tx.origin` holds `SUBMITTER_ROLE` on the Escrow — must be BYOS's submitter, not a rival solver replaying public calldata.
3. `block.timestamp <= proposal.validUntil` — proposal not expired.
4. `proposal.nonce` not previously executed or cancelled on this instance — replay protection and cancellation enforcement.
5. EIP-712 signature over `ProposalData + interactionsHash` under this instance's domain is valid for `SUB_SOLVER` — verified via ECDSA `ecrecover` when `SUB_SOLVER` is an EOA, or via EIP-1271 `isValidSignature` when `SUB_SOLVER` is a contract — proves the sub-solver consented to this route, token pair, and instance.

Then:
1. Records `GPv2Settlement`'s current buy-token balance.
2. Executes each interaction as `call(gas, target, value, calldata)`.
3. Asserts the settlement's buy-token balance grew by at least `minBuyAmount`. Reverts if not.
4. Reverts with `Trampoline_GasLimitExceeded` if the measured execute-body gas exceeds the signed `gasLimit`.

Emits `Executed(orderUidHash, delta, floor, ceiling, gasUsed)` where `floor` = `minBuyAmount` and `ceiling` = `quoteBuyAmount`.

See [signed execution gas budget](design-document#signed-execution-gas-budget) for what `gasUsed` measures.

#### Nonce cancellation

`cancelNonces(uint256[] _nonces)` permanently invalidates nonces. Only `SUB_SOLVER` can call it. Each available nonce is set in `noncesUsed` and emits `NonceCancelled`; used nonces are skipped. See [on-chain proposal cancellation](design-document#on-chain-proposal-cancellation).

#### Optional signed token sweep

```solidity
function sweepToken(address _token) external;
```

To use it, add a signed interaction that calls `sweepToken(token)` on the instance itself, with zero value. Other callers revert with `Trampoline_OnlySelf`. It sends the instance's full ERC20 balance of `token` to `SETTLEMENT`, including older residue. An empty balance emits no event. Native ETH is not supported. See [residue](design-document#residue).

#### Residue claim

| Function | What it does |
|---|---|
| `claimToken(address token, address recipient)` | Sub-solver only. Transfers full balance of `token` to `recipient`. Use `BUY_ETH_ADDRESS` for native ETH. |
| `claimTokens(address[] tokens, address recipient)` | Batch claim. |

These cover all remaining tokens, including trade tokens, working capital, intermediate dust, and stray transfers. Claim promptly because outstanding approvals and live signed routes can reach this balance.

#### Views

| Function | Returns |
|---|---|
| `SUB_SOLVER()` | The sub-solver address (proposal signatures must recover to this). |
| `SETTLEMENT()` | `GPv2Settlement` address (only allowed `execute` caller). |
| `DOMAIN_SEPARATOR()` | Frozen EIP-712 domain hash with this instance as `verifyingContract`. |
| `eip712Domain()` | ERC-5267 fields: BYOS, version 0.1, factory deployment-time chain ID, and this instance address; `fields = 0x0f`, no salt or extensions. |
| `ESCROW()` | Escrow address (submitter registry). |
| `noncesUsed(uint256)` | Whether a nonce has been executed or cancelled on this instance. |

### Events

| Event | When |
|---|---|
| `Executed(bytes32 orderUidHash, uint256 delta, uint256 floor, uint256 ceiling, uint256 gasUsed)` | Route executed. `delta` = actual buy-token balance growth; `floor` = signed `minBuyAmount`; `ceiling` = signed `quoteBuyAmount`; `gasUsed` = measured execute-body gas, checked against the signed `gasLimit`. |
| `NonceCancelled(uint256 nonce)` | A previously available nonce was explicitly cancelled; `nonce` is indexed. |
| `TokenSwept(address token, uint256 amount)` | A signed self-call sent a nonzero ERC20 balance to settlement. |
| `ResidueClaimed(address token, uint256 amount, address recipient)` | Sub-solver claimed residue. |

### Errors

| Error | Cause |
|---|---|
| `Trampoline_OnlySelf()` | `sweepToken` caller is not the instance itself. |
| `Trampoline_OnlySettlement()` | Caller is not `GPv2Settlement`. |
| `Trampoline_UnauthorizedSubmitter()` | `tx.origin` does not hold `SUBMITTER_ROLE`. |
| `Trampoline_ProposalExpired()` | `block.timestamp > validUntil`. |
| `Trampoline_NonceAlreadyUsed()` | Nonce was consumed in a prior execution or explicitly cancelled. |
| `Trampoline_InvalidSignature()` | Recovered signer is not `SUB_SOLVER`. |
| `Trampoline_FloorNotMet(uint256 delta, uint256 floor)` | Route delivered less than the signed `minBuyAmount` floor. Settlement reverts entirely. |
| `Trampoline_GasLimitExceeded(uint256 gasUsed, uint256 gasLimit)` | Measured execute-body gas exceeded the signed `gasLimit`. |
| `Trampoline_OnlySubSolver()` | `cancelNonces` / `claimToken` / `claimTokens` caller is not the sub-solver. |
| `Trampoline_EthClaimFailed()` | Native ETH transfer failed during `claimToken`. |

### How BYOS interacts with Trampoline

- **At simulation**: builds a full `settle()` call via `eth_estimateGas` that includes `trampoline.execute(...)`. Uses state overrides for `AnyoneAuthenticator` and `SUBMITTER_ROLE`.
- **At settlement**: the driver's encoded calldata includes two interactions — `sellToken.transfer(trampoline, sellAmount)` followed by `trampoline.execute(proposal, route, ...)`. The Trampoline address is computed from the sub-solver address via CREATE2, never stored.
- **At post-settlement accounting**: reads the `Executed` event from the settlement transaction receipt. When `minBuyAmount < quoteBuyAmount`, the `delta` and `ceiling` fields determine whether the sub-solver's escrow is debited or credited ([`#post-settlement-buffer-accounting`](design-document#post-settlement-buffer-accounting)).
- **Never directly writes to Trampoline state.** BYOS execution writes happen within `execute` during settlement; sub-solvers can independently invalidate nonces through `cancelNonces`.

## TrampolineFactory

CREATE2 deployer for Trampoline instances. Freezes its deployment-time chain ID and passes it to every instance; each instance constructs its own proposal domain. The factory domain is reserved for off-chain API read and cancellation authentication.

### Functions

| Function | What it does |
|---|---|
| `ensureDeployed(address subSolver) → address` | Idempotent CREATE2 deployment. Returns the instance address. Callable by anyone. Salt = `bytes32(uint256(uint160(subSolver)))`. |
| `addressOf(address subSolver) → address` | Computes the deterministic CREATE2 address. Works before deployment (counterfactual). |
| `eip712Domain()` | ERC-5267 fields with the frozen chain ID and factory as `verifyingContract`; not a proposal-signing domain. No domain hash getter is exposed. |
| `SETTLEMENT() → address` | `GPv2Settlement` address baked into instances. |
| `ESCROW() → address` | Escrow address baked into instances. |

### Events

| Event | When |
|---|---|
| `TrampolineDeployed(address subSolver, address instance)` | First deployment for a sub-solver. |

### How BYOS interacts with TrampolineFactory

- **At signature verification**: resolves `addressOf(subSolverAddress)` and reads the instance's `eip712Domain()` before ECDSA or EIP-1271 verification.
- **At validation**: calls `addressOf(subSolver)` to resolve the Trampoline address for simulation. Cached — addresses are immutable.
- **At settlement crafting**: uses `addressOf` to compute the CREATE2 address for encoding the `transfer` and `execute` interactions. Pure local computation (keccak256 + ABI encoding), no RPC.

## Key design decisions

Rationale for each decision lives in the [ADRs in `byos-contracts`](https://github.com/bleu/byos-contracts/tree/main/docs/adr). This section summarizes the final state.

### One Trampoline instance per sub-solver

Each sub-solver gets its own isolated sandbox at a deterministic CREATE2 address. This confines approvals and residue to the originating sub-solver, enables on-chain attribution (the CREATE2 address in calldata identifies who ran), and permits safe approval reuse across that sub-solver's settlements.

### ERC20 for escrow balance

Using an ERC20 (rather than a plain `mapping`) enables collateral transfer for key rotation without the uncollateralized gap of a withdraw-and-redeposit cycle. The token is transfer-restricted and deliberately won't integrate with DeFi.

### Blanket operator debit authority

The operator can debit any sub-solver up to their full balance without per-proposal signature gating. Per-debit EIP-712 verification was rejected: it adds gas and complexity for marginal benefit, since the operator is already trusted and debited funds go to the Owner, not the operator.

### Signature-gated execution (non-repudiation)

The sub-solver's EIP-712 signature over the proposal (including `interactionsHash`) means BYOS cannot fabricate faults by substituting different interactions. A reverted settlement's calldata proves exactly what the sub-solver authorized, making Track A debits verifiable by any third party.

### Submitter gate via `tx.origin`

Once BYOS settles a proposal, its signature and route are public calldata. The `tx.origin` must hold `SUBMITTER_ROLE` on the Escrow, preventing rival solvers from replaying the `execute()` call in their own settlements. Covers both direct submission and CoW's `Solver7702Delegate` auxiliary accounts.

### Balance-delta floor check

`execute` measures the settlement's buy-token balance growth rather than checking an exact transfer amount. This supports over-delivery, both order kinds, and routes that deliver output directly to the settlement rather than to the instance.

### Nonce-based replay protection

Each Trampoline instance tracks used nonces in a `mapping(uint256 => bool)`. Nonces are unordered — any `uint256` is valid as long as it hasn't been executed or cancelled on the instance. This provides hard replay protection independent of BYOS trust, at the cost of 20k gas for the first use of each nonce.

### Deposit-time Trampoline deployment

Deploying the instance when escrow is deposited (not lazily during settlement) keeps the settlement hot path clean — no per-settlement deployment gas, no existence guard. The one-time deploy cost is paid by the depositor.

### Immutable contracts, no proxies

No proxy, no upgrade key. A v2 is a new deployment. The factory redeployment invalidates all outstanding signatures.

### Single-order solutions

One proposal commits to one order, and one settlement carries one proposal. Under the fair combinatorial auction (CIP-67), coincidence of wants is small and netting surplus rarely exists. Sub-solvers are DEXes and routing APIs that want to quote and sign one order at a time.
