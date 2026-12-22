# Paga notes

**Sources:**
- **[Spec]**: Paga's developer documentation (`developer-docs.paga.com`, v1.5), read
  22 December 2026. The pages read were marked as updated in November 2026.
- **[Example code]**: the example project's Paga sandbox code and integration notes.
- **[Unverified]**: neither source confirms it.

**Testing status:** the example project's records say that **no end-to-end Paga sandbox
transaction was ever demonstrated**. Its tests cover hashing and configuration guards with no
network, plus database tests with simulated Paga responses. Live calls were disabled in code.
Nothing here has been tested against Paga.

## APIs, hosts and authentication

| API | Sandbox | Live | Auth | Label |
|---|---|---|---|---|
| Collect, Direct Debit and every other API not on `mypaga.com` | `beta-collect.paga.com` | `collect.paga.com` | HTTP Basic (`publicKey:secretKey`) + `hash` header | [Spec] |
| Business API (bank list, validation, bank transfers, balance) | `beta.mypaga.com` | `www.mypaga.com` | `principal` (public key) and `credentials` (secret key) headers + `hash` header | [Spec] |
| Checkout "verify a charge" | (see the docs) | (see the docs) | HTTP Basic only, no hash | [Spec] |

- **IP allow-listing is required for every Paga API, in sandbox and live.** Requests from an address
  that isn't registered in the business portal are rejected, even with valid keys. Register your
  servers' outgoing IPs. Serverless platforms may need a fixed egress IP. [Spec]
- Keys work only once Paga has approved the account. [Spec]

## Hashes

- **Request hash:** SHA-512 of specific parameter values **concatenated in the order the docs give
  for that endpoint**, followed by your hash key, sent in the `hash` header. The fields differ for
  each endpoint. [Spec]
- For the payment-request endpoints, the docs say to use an empty string for a `payer` value you
  leave out. [Spec] The example applied the same rule to every hash. [Example code]

| Operation | Hash input (then SHA-512) | Label |
|---|---|---|
| Deposit to bank, and validate deposit to bank | `referenceNumber + amount + destinationBankUUID + destinationBankAccountNumber + hashKey` | [Spec] |
| Business account balance, and transaction status | `referenceNumber + hashKey` | [Spec] |
| Create payment request (collect) | `referenceNumber + amount + currency + payer.phoneNumber + payer.email + hashKey` | [Spec] |
| Payment request status | `referenceNumber + hashKey` | [Spec] |
| USD payment status | `referenceNumber + paymentCurrency + hashKey` | [Spec] |
| Refund or cancel a payment request | `referenceNumber + refundAmount + hashKey` | [Spec] |
| Subsidiary charge or top-up | `referenceNumber + amount + currency + narration + hashKey` | [Spec] |
| Subsidiary transfer | `referenceNumber + sourceAccountIdentifier + destinationAccountIdentifier + amount + currency + narration + hashKey` | [Spec] |

## Callbacks (Paga to your server)

| Callback | Where the hash is | Hash input | Other rules | Label |
|---|---|---|---|---|
| Checkout payment notification | `hash` field in the body. The page also lists an `x-paga-hash` header. | `amount + timeStamp + paymentReference + hashKey`, with `amount` exactly as received (for example `10.00`) | Respond 200. Don't fulfil from the browser redirect. | [Spec] |
| Subsidiary-account funding | `x-paga-hash-v3` header (not the body). Fields named in `x-paga-hash-v3-parameters`. | `transactionReference + transactionDate + amount + accountNumber + timestamp + hashKey` | Respond `{"status": "SUCCESS"}` | [Spec] |
| Subsidiary charge, top-up or transfer | `hash` field in the body. The page also lists an `x-paga-hash` header. | `externalReferenceNumber + transactionDate + amount + accountNumber + hashKey` | `amount` is a formatted string with commas (`1,000.00`). **Don't convert it before hashing.** A transfer sends one callback, for the source account only. | [Spec] |
| Bank transfer (deposit to bank) | `x-paga-hash` header | `referenceNumber + transactionDate + transactionId + amount + sessionId + hashKey`, each value exactly as received | Decide on `responseCode`. Paga **retries until it gets HTTP 200 with `{"status": "SUCCESS"}`**, with a new `x-paga-attempt-id` each time. **De-duplicate on `referenceNumber`.** | [Spec] |
| USD bank transfer | The docs page shows **no hash or signature** | — | `CAPTURED` when the payment clears, `FUNDING_FAILED` if Paga received money but couldn't accept it. Index by `referenceNumber` and `paymentId`, and don't fulfil twice on a repeat. | [Spec] (as of the date read) |

- The example also checked that the bank-transfer callback's `x-paga-hash-parameters` header named
  exactly the expected fields. [Example code] That header is not on the page summarised above.
  [Unverified]
- Compare hashes in constant time, after checking that the value is 128 hex characters.
- **Hash the raw string values, then parse amounts exactly** into minor units. Never use floats
  (see `money-and-ledger.md`).

## Statuses and outcomes

- **Business API: decide on `responseCode`, not `status`.** `0` means success, or for a transfer
  request, *accepted*. **A non-zero code is not necessarily a failure.** It can mean pending, a
  duplicate reference or failed. Look it up in that API's error-code list before retrying or
  refunding. [Spec]
- **Transaction status** checks only reach transactions from **the last 48 hours**. [Spec] Run
  your recovery jobs well within that window, and use transaction history beyond it.
- The bank-transfer notification includes `reversalId`, which is set if the money was returned
  to your balance. [Spec] Re-credit a user only when the status shows a reversal for the exact
  amount.
- **Collect status:** the outer `statusCode` only says whether *your status request* worked. The
  payment's own status is in `data.statusCode`. For USD, `1` means still pending. [Spec]
- **Checkout verify:** `status_code` `0` means paid, `2` means pending. [Spec]
- **Balance:** check `availableBalance`, not `totalBalance`, before a payout run. [Spec]
- **Validate before paying:** `validateDepositToBank` returns the account holder's name and the
  fee. [Spec] A matching name shows that the account exists. It does not prove that the account
  belongs to your verified user (example audit finding).

## Idempotency

| Operation | Behaviour with a repeated reference | Label |
|---|---|---|
| Subsidiary charge | "Retrying with the same `referenceNumber` never moves money twice" | [Spec] |
| Refund of a payment request | Reusing a `referenceNumber` returns status code `102` and never refunds twice. Each partial refund needs its own reference. | [Spec] |
| Deposit to bank | A duplicate reference is one of the possible non-zero `responseCode`s | [Spec]. Whether a retry is always safe: [Unverified] |
| Subsidiary top-up and transfer | Not stated on the pages read | [Unverified] |

Even where a repeat is safe, **look up the earlier outcome first**.

## Subsidiary (virtual) accounts

- Each one is a real Paga account with its own NUBAN and history, and **you, the merchant, remain
  its legal owner**. Only **NGN** is supported. [Spec]
- Leaving out `autoSweep` creates a ledger-backed account that holds funds. Setting
  `autoSweep.destination` creates a virtual account that settles onward. Charge and top-up are not
  available on virtual accounts. [Spec]
- Holding funds for users this way has legal implications. The example project treated written
  confirmation from Paga, and legal advice, as conditions before going live.

## Paga's own guidance worth following [Spec]

- Don't treat a payout as complete when you send it. Check status a few seconds later, with
  exponential backoff, and **keep it pending rather than assume success**.
- Use notifications first, and check status once one arrives. Still keep a scheduled status check
  as a fallback for lost notifications (see `verification-and-webhooks.md`).
- Map Paga errors to clear messages, and never show raw error text to users.
- Paga's go-live list includes: approved live account, live keys in environment variables, live
  base URLs, live server IPs allow-listed, live callback URL with hashes verified, status checks
  with backoff, and a small real transaction tested end to end.

## Lessons from the example's audits

These are general mistakes the example's Paga integration made, which its own audits found.

1. **An unsigned callback must not set an amount.** The USD webhook has no documented signature.
   The code took the converted amount from it, capped at the requested amount. The audit rated
   this **critical** and the USD path was paused. *Rule: amount, currency, recipient and reference
   must come from authenticated provider data.*
2. **A signed callback is still not proof of the final state.** Payout and account callbacks
   changed money state directly, and some fields used for the state were outside the signed
   fields. *Rule: act only on signed fields, and confirm with a status query.*
3. **Look up before resending.** Retry paths could resend with the same reference without first
   confirming the earlier outcome.
4. **A non-final payout status isn't a refund.** Keep the withdrawal reserved until a reversal for
   the exact amount is confirmed. Record a settlement callback that arrives after a re-credit as a
   possible duplicate payout.
5. **Before a bank payout:**
   - validate the beneficiary again;
   - check that `availableBalance` covers the amount, fee and VAT;
   - fix the destination when the request is made;
   - have someone other than the requester approve it.
6. **User balances** were summed from capped history lists, and a wallet without a snapshot
   showed zero. *Rule: total from full records, and show "balance unavailable" rather than 0.*
7. **Floats:** some callback paths converted amounts with `Math.round(amount * 100)`. *Rule:
   parse the exact string.*

## Sandbox test data [Spec]

- Test bank account: Access Bank `0000000000`. Paga also lists test Paga accounts and test cards
  on its Test data page.
- A **bank-transfer simulator** sends test deposits to account numbers in the test environment
  only.
- Test values don't work in live.

## Questions to ask Paga before go-live

1. Written confirmation that your use case is allowed (for example a marketplace, holding
   balances, paying third parties), and how KYC applies to the people behind subsidiary accounts.
2. Whether the USD webhook can be authenticated, and how to obtain authenticated settlement data
   (NGN amount, currency, recipient) for converted collections.
3. Idempotency of repeated references for top-ups, transfers between accounts and bank transfers.
4. Retry schedule and ordering guarantees for each callback type.
5. Fees and VAT on transfers and payouts, and limits.
