# Paystack notes

**Sources:**
- **[Spec]**: Paystack's published OpenAPI specification (`github.com/PaystackOSS/openapi`,
  `dist/paystack.yaml`, main branch, read 22 December 2026).
- **[Example code]**: the example project's sandbox client.
  It was tested only against a simulated Paystack inside its test suite, and **never against
  Paystack's real sandbox**.

Paystack's documentation website refused automated access (a bot check) when this was written,
so nothing here is confirmed from it. Check every item against the current docs before you rely on it.

## Basics

| Item | Value | Label |
|---|---|---|
| Base URL | `https://api.paystack.co` | [Spec] |
| Auth | `Authorization: Bearer <secret key>` | [Spec] |
| Response envelope | `{ status, message, data }`, with `meta` for lists | [Example code] |
| Amounts | Integer subunits: kobo for NGN, pesewas for GHS, cents for ZAR | [Spec] |
| Test and live key prefixes | `sk_test_` and `sk_live_` (the spec only says `sk_domain_xxxxxx`) | [Example code] |

## Endpoints used for a checkout flow

| Purpose | Endpoint | Label |
|---|---|---|
| Create a checkout | `POST /transaction/initialize` (email, amount, currency, reference, callback_url, metadata) → `authorization_url` | [Spec] |
| Verify | `GET /transaction/verify/{reference}` | [Spec] |
| List transactions for reconciliation | `GET /transaction` with `from`, `to`, page parameters | [Spec] |
| Refund | `POST /refund` (transaction, amount, currency, merchant_note) | [Spec] |
| Fetch a refund | `GET /refund/{id}` | [Spec] |
| Retry a `needs-attention` refund | `POST /refund/retry_with_customer_details/{id}` | [Spec] |
| Disputes | `GET /dispute`, `/dispute/{id}`, `/dispute/{id}/evidence`, `/dispute/{id}/resolve` | [Spec] |
| Banks and account-name lookup | `GET /bank`, `GET /bank/resolve` | [Spec] |
| Subaccounts (splits) | `POST /subaccount` | [Spec] |

**Page-size parameter names:** the example project found that the spec names the page size `per_page` on
`GET /transaction` but `perPage` on `GET /refund`, and sends both. It pages until the reported page
count, not until a short page. **[Example code]**

## Statuses

| Object | Values | Label |
|---|---|---|
| Transaction (list filter values) | `success`, `failed`, `abandoned`, `reversed` | [Spec]. This is a filter list, and may not be every value `verify` can return. |
| Other transaction values seen in the example's mapping | `ongoing`, `pending`, `processing`, `queued`, all mapped to pending | [Unverified] |
| Refund | `pending`, `processing`, `processed`, `failed`, `needs-attention` | `needs-attention` is [Spec]. The rest are [Unverified]. |
| Dispute (filter values) | `awaiting-merchant-feedback`, `awaiting-bank-feedback`, `pending`, `resolved` | [Spec] |

Map anything you don't recognise to **pending**.

## Duplicate reference

Re-initialising with a reference that was already used returns an error with
`code: duplicate_reference` ("Duplicate Transaction Reference"). **[Spec]** (error example).
When you get it, treat the attempt as already created: verify it, and don't make a new one.
Whether a retried `initialize` that *did* reach Paystack returns this error, or the original link,
is **[Unverified]**.

## Splits (subaccounts)

- `initialize` accepts `subaccount`, `transaction_charge` (a flat amount for the main account,
  which overrides the subaccount's percentage) and `bearer` (`account` or `subaccount`: who pays
  Paystack's fee). **[Spec]**
- The example project used `bearer: account`, so the recipient wasn't charged the fee. It refused to
  create the payment if its own share couldn't cover the expected fee, and held the payment if the
  actual `fees` reported by verify were larger than its share. **[Example code]**
- **Check the split recipient on verify.** The example compares `data.subaccount.subaccount_code`
  with the expected subaccount. Its audit found that an earlier version let a *missing* field pass.
  The fix treats it as a mismatch. Whether verify always returns the subaccount for split
  transactions is **[Unverified]**.
- "Collected" isn't "paid to the subaccount". The example had Finance confirm settlement by hand,
  because it found no confirmed API for subaccount payout status. **[Unverified]**

## Webhooks

- **Signature:** the example uses header `x-paystack-signature`, the **hex HMAC-SHA512 of the raw
  body, keyed with the secret key**. **[Unverified]** The example's own notes say this came
  from secondary sources, and that a newer `Paystack-Signature` scheme with a separate signing
  secret may exist. Confirm the current scheme before enabling webhooks.
- **Event ID:** the example found no event ID in the payload, and used a SHA-256 of the raw body
  to detect redeliveries. **[Example code]**
- **Event names:** the example routes `charge.*` to payment verification and `refund.*` to refund
  lookup, and records everything else. **[Example code]** For the full list, retry schedule and IP
  allow-list: **[Unverified]**.
- In every case, **re-verify through the API** before changing state. See
  `verification-and-webhooks.md`.

## Questions to ask Paystack before go-live

These came from the example project. None had been answered when this was written.

1. Current webhook signature header and scheme, retry schedule and source IPs.
2. Complete transaction and refund status lists.
3. Refunds on split payments: how the refund is divided between the main account and the subaccount,
   time limits, whether the fee is returned, and whether a refund can carry a merchant reference.
4. Subaccount settlement schedule, first-payout hold, and how to confirm that a subaccount was paid.
5. Marketplace or split eligibility for your business, and subaccount KYC requirements.
6. Fees, the fee cap and VAT for your country. Whether the fee is charged on the full amount when
   split.
7. Behaviour of a retried `initialize` and `refund`, and rate limits.
8. Sandbox test cards and banks for success, failure and pending, and any sandbox-vs-live
   differences.
9. Data processing agreement, retention and data location.

## What the example project tested, and how

All of the following ran against a **simulated Paystack inside its test suite** (any other
host failed the test). None of it ran against Paystack's sandbox or live API:

- a successful split payment confirmed by verify, with duplicate and late webhooks;
- invalid signatures rejected and not stored;
- pending, failed and abandoned payments, and a late success caught before a new attempt;
- a second success held as a duplicate and refunded;
- mismatches in amount, currency, reference and split recipient held, with suspense entries;
- a reversal not reopened as success;
- provider downtime;
- partial and full refunds, concurrent refunds sent once, uncertain refunds looked up first;
- reconciliation paging.
