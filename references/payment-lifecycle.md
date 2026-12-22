# Payment lifecycle: duplicates, failures, refunds, disputes, reconciliation

## State machine

Model each payable item (order, milestone, invoice) and each provider attempt with explicit
states and allowed transitions. For example:

```
Payable: DUE → PAYMENT_INITIATED → COLLECTED → PAID_OUT
                     ↓                  ↓
               PAYMENT_FAILED    REFUND_REQUESTED → REFUNDED
Attempt: CREATED → INITIALIZED → PENDING → SUCCEEDED | FAILED | ABANDONED | REVERSED
         plus AMOUNT_MISMATCH and DUPLICATE (both held for review)
```

- Each change runs in a transaction that **checks the current state** (`UPDATE ... WHERE id = ?
  AND status IN (...)`, or a version number), writes an audit record and posts any ledger effect
  with a fixed key.
- If the provider reports a state you can't reach from the current one, record an exception for
  review. Don't force the change.
- Separate **collected** (the provider has the money) from **paid out** (the recipient has it).
  Confirm settlement separately.

## Preventing duplicate payments

1. **One open attempt per item.** Take a per-item lock (for example a Postgres advisory lock or
   `SELECT ... FOR UPDATE`), reuse an open attempt if there is one, and create a new one only from
   an allowed state.
2. **Your own unique reference per attempt**, saved before calling the provider. If the provider
   rejects it as a duplicate, look the reference up instead of creating another.
3. **Check the previous attempt before opening a new one.** A "failed" or "abandoned" checkout
   link may still be paid. Verify the previous attempt first. If it's pending, ask the customer
   to wait. If it succeeded, stop.
4. **A second success is a duplicate, not a no-op.** Under the item lock, if another attempt for the
   same item has already succeeded, mark this one `DUPLICATE`, post it to a holding account, put
   the item on hold and refund the duplicate. Never quietly ignore it.
5. **Re-check eligibility when resuming.** A saved checkout URL must not bypass holds, changed
   recipients or a changed payment mode. Resume through your server, not by re-opening the link.
6. **Disable the pay button while a request is in flight**, but rely on the server checks above,
   not the button.

## Failed, cancelled and abandoned payments

| Case | Treatment |
|---|---|
| **Pending** or unknown status | Change nothing and check again later. |
| **Failed** | Mark the attempt failed. The item can be paid again with a new attempt. |
| **Abandoned** (checkout opened, not completed) | The customer may still finish. Give it a grace period (the example project used one hour) before treating it as failed, and keep checking for a late success. |
| **Cancelled by the customer** | Treat as failed or abandoned for that attempt. Don't cancel the item itself. |
| **Reversed** after success | Put the item on hold for review. Don't reopen it as payable automatically, and don't assume who bears the loss. |
| **Provider unavailable** | Keep the attempt. Show "try again shortly". Complete the same attempt when the provider is back. |

Show customers a "confirming payment" state after the redirect until the server has verified.

## Refunds

- Each refund request has an **idempotency key** from the caller. Repeating the key returns the
  same refund. The same key with a different item or amount is an error.
- **Cap** the total of active and processed refunds at the amount collected, under a lock on the
  payment, so concurrent requests can't over-refund.
- Allow **partial refunds**, with the remainder tracked.
- Claim the send in a transaction, so only one process submits it. If the provider call's outcome is
  unknown (timeout), mark it `UNCERTAIN`, then **look it up** (by the provider's refund ID, or by
  listing refunds for the transaction) before any resend. After a grace period (the example
  used 30 minutes), hand it to a person.
- Statuses such as "needs attention" need a person or a provider-specific follow-up. Don't
  retry blindly.
- Decide and document what happens to fees, and to money already paid out to a recipient,
  **before** go-live. The example project left post-settlement refunds and fee returns as open
  questions for the provider.

## Disputes and chargebacks

- Store dispute and chargeback events. Put the item on hold and alert Finance or the owner.
- Don't automate the accounting until you know the provider's contract: who is debited, when,
  and what evidence you can submit. The example project recorded reversals as holds and had
  **not** built chargeback accounting.
- Keep evidence (delivery records, approvals, communications) linked to the item, so you can answer
  a dispute within the provider's deadline. **[Unverified]** Deadlines vary by provider and
  scheme.

## Reconciliation

Run it on a schedule (for example daily) and on demand:

1. Fetch the provider's transactions and refunds for a time window. **Read every page**: use the
   reported page count, not "stop at a short page". Add a margin at the window's edges so records
   just outside don't show up as missing.
2. Compare each record with yours: status, amount, currency, fees and recipient.
3. Compare your ledger balances with what your records say should be held.
4. Record every difference as a reconciliation item (expected and actual). **Never change a
   payment automatically** because of reconciliation. A person resolves it.
5. Flag collected payments not confirmed as paid out after N days.

Typical differences: a provider success you have as pending (a lost webhook), amounts that don't
match, unknown references, refunds without a local record, and a fee larger than expected.
