# Glossary

The stable domain language for BYOS. Every term below is defined here and nowhere else — implementation repos use this vocabulary in issues, ADRs, tests, metric names, and code, and their own `CONTEXT.md` files define only what is local to them.

If a concept you need is not here, that is a signal. Either you are inventing language the project does not use, or there is a real gap worth flagging.

Source RFP: [Bring Your Own Solver (BYOS)](https://forum.cow.fi/t/rfp-bring-your-own-solver-byos/3469) · [accepted grant application](https://forum.cow.fi/t/grant-application-cow-byos-bring-your-own-solver/3476). CoW protocol background: [fee collection](reference/cow-fee-collection), [slashing policy](reference/cow-solver-slashing-policy), [auctions](reference/solver-auctions), [CIPs](reference/solver-cips).

## What BYOS is

A **bonded CoW solver** whose proposed solutions are sourced from **external sub-solvers**. Sub-solvers submit signed routing proposals against specific order UIDs, collateralized by an escrow balance held by BYOS. BYOS retains exclusive control over on-chain settlement submission. From the protocol's perspective BYOS is a single, ordinary bonded solver — the sub-solver relationship is entirely internal to BYOS.

v1 targets **Ethereum mainnet + Gnosis**. Out of scope: a BYOS-operated orderbook, reward pass-through to sub-solvers, cross-chain escrow accounting, and BYOS's own bonding capital.

## Two risk classes

The core economic framing. Everything about escrow, penalties, and gatekeeping follows from this split.

| | Track A — gas + revert penalty | Track B — EBBO / fairness slash |
|---|---|---|
| Determined by | On-chain fact (tx reverted) | Off-chain CIP-52 certificate + DAO |
| Timing | Seconds to about one accounting week | Days, up to 3 months |
| Attributable cleanly? | Yes (tx to proposal) | Murky; BYOS *chose* to settle it |
| Recoverable from escrow? | Yes | Only if funds are still present; otherwise BYOS eats it |
| Primary defense | Escrow debit | BYOS pre-settlement **gatekeeping** |

## Terms

- **Sub-solver** — an external party that computes a route for a specific order and submits a signed proposal to BYOS. Never holds submission keys; never calls `settle`. Identified by its declared address, verified by an EIP-712 signature against its instance domain (ECDSA or EIP-1271); that same address is its escrow key and its Trampoline CREATE2 salt. It is `sub_solver`, never plain `solver` — in CoW's vocabulary `solver` means BYOS itself.

- **Proposal** — an EIP-712-signed message authorizing BYOS to attempt a settlement of a specific route, and consenting to the associated escrow risk. Immutable: amounts (`sellAmount`, `minBuyAmount`, `quoteBuyAmount`), interactions, expiry, nonce, and signature form one signed unit, so there is no update operation. One proposal commits to exactly one order. Field-level definition is in [the design document](design-document#proposal-schema); the wire shape is in `byos-service`'s [`crates/byos/openapi.yml`](https://github.com/bleu/byos-service/blob/main/crates/byos/openapi.yml).

- **Nonce** — an unordered `uint256` chosen by the sub-solver. Successful execution or explicit cancellation permanently makes it unavailable on that Trampoline instance.

- **On-chain proposal cancellation** — the sub-solver permanently invalidates nonces through its Trampoline, without BYOS. It blocks all proposals that use those nonces. See [the design document](design-document#on-chain-proposal-cancellation).

- **Trampoline** — the per-sub-solver contract that receives `sellAmount`, executes the signed interactions as itself, and enforces `minBuyAmount` as a floor on settlement's buy-token balance growth. Routes deliver output directly or through an optional signed self-call to `sweepToken`. Unswept tokens are reclaimable residue. One immutable instance per sub-solver at a deterministic CREATE2 address. See [the design document](design-document#trampoline).

- **Escrow** — a per-chain, native-token ERC20 contract holding sub-solver collateral keyed by sub-solver address. Tokens are minted 1:1 with deposited ETH and burned on withdrawal or debit; `balanceOf` is the single source of truth. The collateral at risk is the *only* sub-solver capital BYOS ever touches — trade capital flows atomically through `GPv2Settlement` into the Trampoline and back. See [the design document](design-document#escrow).

- **Owner** — the secure wallet (multisig or Safe) that owns the Escrow. Receives debited funds, sets the operator, grants and revokes submitters, and configures the withdrawal and transfer cooldowns. Ownership transfer is two-step.

- **Operator** — an EOA held by the BYOS service for automated operations: debit, freeze, unfreeze, pause, unpause. Cannot withdraw funds or change configuration. A compromised operator can grief but not steal.

- **Submitter** — an EOA the BYOS service submits settlements from. Holds the Escrow's `SUBMITTER_ROLE`; `Trampoline.execute` requires `tx.origin` to be one. Covers both the allow-listed solver EOA and the auxiliary accounts of CoW's `Solver7702Delegate` parallel path, since there the auxiliary account is `tx.origin`. Rotation is a role change by the Owner, not a redeploy.

- **Cooldown** — the waiting period between requesting and executing an escrow withdrawal. Withdrawal is all-or-nothing: requesting drops effective balance to zero immediately, so a sub-solver is offline for new proposals for the duration.

- **Transfer cooldown** — the minimum wait between requesting a [collateral transfer](design-document#collateral-transfers) and calling `executeTransfer(sender, id)`. Anyone can execute the request after the cooldown. During the wait, the operator can still debit the sender's collateral.

- **Pause** — an operator-triggered global stop that blocks transfer requests, transfer execution, and withdrawal execution. Deposits, debits, withdrawal requests, request cancellations, and debit sweeps stay available. The first response to detected malicious transfer activity; should last minutes, not hours.

- **Freeze** — an operator action that blocks withdrawal execution for one sub-solver address while a Track B investigation is open. It also blocks transfer requests and execution if the address is the sender or recipient. Freeze does not affect effective balance. Deposits to a frozen address are allowed.

- **Debit (Track A)** — routine, provable recovery of `gas + c_l` from escrow when a winning settlement carrying a proposal reverts on-chain, misses its deadline, or is abandoned after winning. See [the design document](design-document#track-a).

- **Slash / clawback (Track B)** — rare passthrough of a CoW EBBO or fairness penalty (CIP-52) to the responsible sub-solver's escrow, mirroring the process CoW runs against BYOS. The service tracks a 5× off-chain reserve against pending claims. See [the design document](design-document#track-b).

- **Attribution** — mapping a settlement transaction back to the sub-solver whose proposal it contained. Enforced by settling one sub-solver per settlement transaction; the per-sub-solver Trampoline CREATE2 address in the calldata self-evidences which sub-solver's route ran.

- **Gatekeeping** — BYOS's *preventive* control: validating each proposal (simulation, hook presence, EBBO baseline price) before settling. Distinct from escrow, which is *recovery*. Best-effort and non-exculpatory — passing gatekeeping does not absolve a sub-solver.

- **Floor and ceiling** (`minBuyAmount` / `quoteBuyAmount`) — the two signed buy-amount fields in a proposal. `minBuyAmount` is the floor: the hard revert threshold the Trampoline's delta check enforces on-chain. `quoteBuyAmount` is the ceiling: the clearing-price commitment used for scoring, gas-cut sizing, and settlement encoding. When both are equal, the proposal behaves as a fixed-amount commitment. When `minBuyAmount` is lower (sell orders only), the sub-solver opts into loose slippage — the gap between `quoteBuyAmount` and the actual delivery is charged against the sub-solver's escrow. Buy orders hard-reject `minBuyAmount != quoteBuyAmount`. See [the design document](design-document#order-flow).

- **Gas cut** — what BYOS keeps back to cover submitting a settlement: exactly the estimated gas cost, in the order's sell token, on every solution it bids. Kept rather than reimbursed. Always on, no rate to configure. Say "gas cut", not "fee": the order's signed `feeAmount` is a different field and is zero on every live order, CoW's **protocol fee** and **network fee** are applied by the driver rather than by BYOS, and the percentage-of-`sellAmount` "BYOS fee" of early drafts never shipped. See [the design document](design-document#gas).

- **`c_l`** — the deployment penalty cap for a proposal, calculated from its native sell value and collateral ratio, bounded by `MIN_COLLATERAL`, and frozen at auction attribution. A revert debit is `gas + c_l`; a non-settlement debit is `c_l + 25,000 × auctionGasPrice`. See [collateral gates](design-document#collateral-gates-and-deployment-penalty-cap).

- **Residue** — tokens left on a sub-solver's Trampoline, such as unconsumed sell tokens, intermediate dust, and working capital. They belong to the sub-solver, which can reclaim them with `claimToken`/`claimTokens`. See [the design document](design-document#residue).

- **Debit shortfall** — the portion of one requested escrow debit that available collateral could not cover, reported alongside actual collection in `Debited`. BYOS records this as a loss, not outstanding sub-solver debt. Distinct from a route's delivery gap recorded in the buffer ledger.

- **`gasLimit`** — the sub-solver-signed maximum gas for the Trampoline `execute` body, measured before refunds and reported as `gasUsed` in `Executed`. It is separate from the full-settlement gas that the service uses for scoring and gas cuts. See [signed execution gas budget](design-document#signed-execution-gas-budget).
