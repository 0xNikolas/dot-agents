# Relay Bridging

## Overview

After confirming the known origin and destination chains against `references/generated/target-mainnets.json`, use Relay
(relay.link) as a read-only source. Use it for cross-chain request status, solver-fill details, and route metadata.

Default to the API base URL:

```text
https://api.relay.link
```

Request history needs an API key. Relay retired `GET /requests/v2` on 2026-11-24, and it now returns 404.
`GET /requests/v3` and `GET /published-requests` reject calls that lack an `x-api-key` header (HTTP 400,
`FST_ERR_VALIDATION`). See the
[Requests v3 migration guide](https://docs.relay.link/references/api/api_guides/migrating-to-requests-v3.md). Use a key
only when the user's environment already provides one. Never print it. `GET /intents/status/v3?requestId=` works without
a key but needs Relay's request ID. Without a key, use the on-chain route below.

Never execute bridge steps from this skill. Do not sign messages, submit deposit transactions, or broadcast a returned
`depositAddress` or `inTxs[].data` as a transaction target. Returned request, deposit, and fill data are for inspection
only.

Relay uses a solver-fill model, not a lock-and-mint bridge. The user sends funds to a per-request deposit address or an
existing shared receiver contract on the origin chain. A Relay solver fills the equivalent amount on the destination
chain. The deposit later reimburses the solver. Two addresses recur across requests and are not user-specific:

- `0xf70da97812CB96acDF810712Aa562db8dfA3dbEF` — Etherscan-labeled "Relay: Solver", Relay's primary solver wallet that
  executes destination-side fills across many chains. It appears as `protocol.solver.address` in request records.
- `0xa5F565650890fBA1824Ee0F21EbBbF660a179934` — Etherscan-labeled "Reservoir: Relay Receiver", a shared RelayReceiver
  contract deployed at the same address on multiple chains that forwards deposits and can execute calls on a solver's
  behalf. Do not attribute a transfer to a specific user solely because it touches this address.

Per-request deposit addresses (`protocol.deposit.origin.depository`) are distinct from the shared receiver above and are
typically unique per request. Do not assume they are stable across requests.

## Read-Only Router

Use this router after confirming the known origin and destination chains against
`references/generated/target-mainnets.json`.

With an API key, call `GET /requests/v3` with the `x-api-key` header. Filter by origin or destination tx hash, user
address, request ID, or order ID. The v3 query parameters and response layout differ from v2. Map them with the
[migration guide](https://docs.relay.link/references/api/api_guides/migrating-to-requests-v3.md) before you read the
report fields below. For the status of a known request ID only, call `GET /intents/status/v3?requestId=<id>`, which
needs no key.

### Keyless on-chain route

Without a key, prove the fill from chain data, for example with indexed logs (Dune `<chain>.logs` /
`<chain>.transactions`) or receipts through provider routing:

1. In the origin deposit receipt, find the RelayDepository log. Its data holds depositor, token, amount and a final
   32-byte request ID.
2. On candidate destination chains, find a transfer from the solver `0xf70da97812CB96acDF810712Aa562db8dfA3dbEF`. It
   should land within seconds to minutes of the deposit, for slightly less than the deposited amount.
3. Confirm the fill transaction's calldata contains that exact 32-byte request ID. Only this match proves the leg. A
   match on amount and time alone is inference, so label it that way.

`GET /intents/status/v3` returned `unknown` for depository-emitted IDs of filled requests (observed 2026-12-08). An
`unknown` status therefore does not disprove a fill.

## Request Fields

| Field                                              | Use                                                              |
| -------------------------------------------------- | ---------------------------------------------------------------- |
| `hash`                                             | Origin or destination transaction hash to look up a request      |
| `id`                                               | Relay-internal request ID (from a prior lookup or explorer link) |
| `orderId`                                          | `protocol.orderId` value from a prior lookup                     |
| `user`                                             | Depositor/sender address. Scopes results to that user's requests |
| `depositAddress`                                   | Per-request deposit address. Scopes results to that address      |
| `chainId` / `originChainId` / `destinationChainId` | Restrict results to requests touching a given chain              |
| `status`                                           | Filter by lifecycle status (see Status Values)                   |
| `startTimestamp` / `endTimestamp`                  | Bound results by Unix timestamp                                  |
| `limit`                                            | Page size, default 20, max 50                                    |
| `x-api-key` (header)                               | Required for `requests/v3` and `published-requests`              |

## Report Fields

When present, extract these fields from the top-level `requests[]` array. Report the extracted fields:

| Field                  | Relay path examples                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| Request ID             | `id`                                                                                     |
| Status                 | `status`                                                                                 |
| Depositor / recipient  | `user`, `recipient`, `protocol.deposit.origin.depositor`                                 |
| Origin chain / tx      | `data.inTxs[].chainId`, `data.inTxs[].hash`, `protocol.deposit.origin.chainId`           |
| Destination chain / tx | `data.outTxs[].chainId`, `data.outTxs[].hash`, `protocol.settlement.destination.fills[]` |
| Deposit address        | `protocol.deposit.origin.depository`                                                     |
| Solver                 | `protocol.solver.address`, `protocol.solver.chainId`                                     |
| Order ID               | `protocol.orderId`                                                                       |
| Currency in / out      | `data.metadata.currencyIn`, `data.metadata.currencyOut`                                  |
| Amounts                | `data.metadata.currencyIn.amount`, `data.metadata.currencyOut.amount`                    |
| USD values             | `data.metadata.currencyIn.amountUsd`, `data.metadata.currencyOut.amountUsd`              |
| Fees                   | `data.fees`, `data.feesUsd`, `data.appFees[]`                                            |
| Timestamps             | `createdAt`, `updatedAt`, `data.inTxs[].timestamp`, `data.outTxs[].timestamp`            |
| Refund                 | `data.failReason`, `data.refundFailReason`                                               |

Amounts under `data.metadata.currencyIn`/`currencyOut` and `data.fees`/`data.feesUsd` are raw integer units in the
token's smallest denomination. Convert with the accompanying `currency.decimals` (or `amountFormatted`, which is already
decimal, when present). Do not divide `amountFormatted` again.

## Status Values

Interpret the top-level `status` field as (per the official API reference):

| Status       | Meaning                                                |
| ------------ | ------------------------------------------------------ |
| `depositing` | Deposit transaction submitted but not yet confirmed    |
| `pending`    | Deposit confirmed. Awaiting solver fill                |
| `success`    | Destination fill completed                             |
| `failure`    | Request failed. Check `data.failReason`                |
| `refund`     | Sender received the deposit refund on the origin chain |

Live samples observed only `pending` and `success` (see Sources). The documentation includes `depositing`, `failure`,
and `refund`, but this pass did not observe them directly.

For `success`, still verify the destination fill transaction with explorer or RPC data when the destination chain is a
target chain. `data.outTxs[].stateChanges[]` lists the observed balance deltas as an additional cross-check.

## Failure Handling

- Empty `requests` array: report that Relay has no record for the hash/user/ID. Continue normal explorer/RPC analysis.
- `404` on `requests/v2` or `400` missing `x-api-key`: the keyed API is unavailable. Use the keyless on-chain route.
- Rate limit `429` or 5xx: back off. Continue explorer/RPC analysis.
- `status: "failure"`: report `data.failReason` when present. Do not attempt remediation transactions.
- Non-target chains in Relay results: report that the leg is outside this skill. For that leg, ask for a feature request
  instead of continuing analysis.
- A transfer touching `0xa5F565650890fBA1824Ee0F21EbBbF660a179934` or `0xf70da97812CB96acDF810712Aa562db8dfA3dbEF` alone
  does not prove attribution to a specific user. Confirm via a request lookup keyed on the actual hash or user address.

## Sources

- https://docs.relay.link/what-is-relay
- https://docs.relay.link/references/api/get-requests
- https://docs.relay.link/references/api/api_guides/migrating-to-requests-v3
- https://docs.relay.link/references/api/get-intents-status-v3
- https://etherscan.io/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef
- https://etherscan.io/address/0xa5f565650890fba1824ee0f21ebbbf660a179934
