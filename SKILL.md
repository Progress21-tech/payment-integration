---
name: payment-integration
description: Use when adding, changing or reviewing code that takes or moves money through a payment provider (checkout, server-side payment verification, webhooks, refunds, disputes, payouts, wallets, split payments, reconciliation), or when preparing a payment integration for go-live. Covers provider-neutral rules plus notes on Paystack and Paga.
---

# Payment integration

Patterns for integrating a payment provider safely. They apply to any stack and any provider.
Provider-specific notes are in `references/paystack.md` and `references/paga.md`.

## Rules that always apply

1. **The server decides whether a payment succeeded.** Never trust a redirect, a client callback,
   a query string or a webhook body. Confirm with the provider's authenticated status API.
2. **Check everything you expected, not just the status:** reference, amount, currency and,
   for splits or payouts, the recipient. Any difference means the payment goes on hold, not
   through.
3. **Store money as integers in the minor unit** (kobo, cents) with the currency next to it.
   Never use floats, and never add up different currencies.
4. **Every money-moving request has your own unique reference**, created and saved *before*
   the provider call. Retries reuse it.
5. **Webhooks are only a prompt to check.** Verify the signature against the raw body, store the
   event once, then re-check the provider and apply the result. Duplicate and out-of-order
   events must end in the same state.
6. **A transaction can't move backwards.** Use an explicit state machine. A late "failed" can't
   undo "succeeded", and a second success on a paid order is a duplicate to refund.
7. **If a request's outcome is unknown, look it up before resending.** A timeout is not a
   failure.
8. **Test and live are separate everywhere:** keys, webhook URLs, databases and feature flags.
   Code refuses a live key where a test key is expected, and the reverse.
9. **Never log secrets, full card or bank numbers, or raw provider payloads** containing personal data.
10. **Don't invent provider behaviour.** If the provider's docs don't say it, mark it unverified
    and ask the provider (see the question lists in the provider references).

## Workflow

| Step | Do | Reference |
|---|---|---|
| 1 | Pick the flow: hosted checkout, bank transfer or virtual account, split, wallet, payout. Write down who holds the money at each moment. | `references/choosing-a-flow.md` |
| 2 | Model amounts as integer minor units, and record each money movement once, so a replay can't post it twice. | `references/money-and-ledger.md` |
| 3 | Create a payment attempt with your reference, then call the provider. | `references/payment-lifecycle.md` |
| 4 | On return or webhook, verify server-side: status, reference, amount, currency, recipient. | `references/verification-and-webhooks.md` |
| 5 | Handle pending, failed, abandoned, cancelled, reversed and duplicate payments. | `references/payment-lifecycle.md` |
| 6 | Refunds: idempotency key, cap at the amount collected, look up before resending. | `references/payment-lifecycle.md` |
| 7 | Reconcile against the provider's records on a schedule. Never auto-correct. | `references/payment-lifecycle.md` |
| 8 | Keep test and live separate, then go through the checklist. | `references/environments-and-go-live.md` |

## When reviewing existing payment code, look for

- A success that is decided from a webhook body, a redirect or a client parameter.
- Amounts parsed with `parseFloat`, `Number(...) * 100` or `Math.round` on decimals.
- No unique constraint on the provider reference or the webhook event ID.
- A retry path that sends a new request when the first outcome is unknown.
- Refunds with no cap at the amount collected, or no idempotency key.
- A status update that does not check the current state (`UPDATE ... WHERE id = ?` only).
- Two separate routes that can pay the same order (for example checkout and wallet).
- Live keys reachable from a test or preview deployment.

## Evidence labels

Claims about providers in this skill are labelled:

- **[Spec]** Confirmed in the provider's published specification or documentation, on the date given.
- **[Example code]** Taken from the example project's code. The provider has not confirmed it.
- **[Unverified]** Believed but not confirmed. Confirm with the provider before you rely on it.

**How the patterns were tested:** the example project (Kintovo) tested them only against
**simulated providers inside its own test suite**. Its records show no transaction against a real
Paystack or Paga sandbox, and nothing has run live. Treat every provider-specific detail as
needing your own sandbox test.
