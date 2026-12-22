# Paga notes

**Sources:**
- **[Example code]**: the example project's Paga sandbox code and its integration notes. Those
  notes say they were reviewed against the Paga Engine documentation marked **v1.5** in November
  2026.
- No Paga documentation could be reached when this skill was written. **No item below is
  [Spec].** Check everything against `developer-docs.paga.com` before you rely on it.

**Testing status:** the example project's records say that **no end-to-end Paga sandbox
transaction was ever demonstrated**. Its tests cover hashing and configuration guards with no
network, plus database tests with simulated Paga responses. Live calls were disabled in code.

## Paga has several APIs, with different auth

The example's notes stress that authentication **differs per product area and must not be
shared across them**. **[Example code]**

| API | Sandbox / live host (as used by the example) | Auth |
|---|---|---|
| Collect (payment requests, subsidiary accounts) | `beta-collect.paga.com` / `collect.paga.com` | HTTP Basic (`publicKey:secretKey`) + `hash` header |
| Business (bank list, account validation, bank payouts, balance) | `beta.mypaga.com` / `www.mypaga.com` | `principal` (public key) and `credentials` (secret key) headers + `hash` header |
| Checkout | `beta-checkout.paga.com` / `checkout.paga.com` | Not integrated by the example |

The example's notes also say that sandbox accounts need Paga's approval, and that Paga checks
calls against **allow-listed IP addresses**, so your server's outgoing IP must be registered.
**[Unverified]**

## Request and callback hashes

- Hash = **hex SHA-512 of specific field values concatenated in a fixed order, followed by the
  hash key**, with missing values as empty strings. **[Example code]**
- **The fields and their order differ for each operation and each callback.** Take them from the
  docs for that endpoint. Don't generalise. Examples the example project used, all
  **[Unverified]**:
  - Checkout notification: `amount + timeStamp + paymentReference + hashKey`.
  - Subsidiary-account operation callback: `externalReferenceNumber + transactionDate + amount +
    accountNumber + hashKey`.
  - Bank payout callback: `referenceNumber + transactionDate + transactionId + amount + sessionId
    + hashKey`. The callback also sends an `x-paga-hash-parameters` header naming the fields. The
    example checked that it matched the expected list exactly before verifying.
- Compare hashes in constant time, after checking that the value is 128 hex characters.
- Some amounts arrive as **strings with formatting** (for example `"1,500.00"`), and you must hash
  the original string. Verify the hash on the raw value, then parse it exactly into minor units.
  Never use floats (see `money-and-ledger.md`).

## Lessons from the example's audits

These are the most useful part of this file. They are general mistakes the Paga integration
made, which its own audits found.

1. **An unsigned callback must not set an amount.** The USD collection webhook had no documented
   signature. The status lookup confirmed that the payment happened, but not the amount credited
   after conversion. The code took the converted amount from the unsigned callback. The audit
   rated this **critical**, and the USD path was paused. *Rule: amount, currency, recipient and
   reference must come from authenticated provider data.*
2. **A signed callback is still not proof of the final state.** Payout and account callbacks
   changed money state directly. The audit asked for an independent status lookup first, and noted
   that some fields used for the state were **outside the signed fields**. *Rule: only act on signed
   fields, and confirm with a status query.*
3. **Look up before resending.** Retry paths for transfers and charges could resend with the same
   reference instead of confirming the earlier outcome. Whether Paga treats a repeated reference as
   a no-op is **[Unverified]**.
4. **A non-final payout status isn't a refund.** Re-credit a user only when Paga's status shows a
   **reversal for the exact amount**. Until then, keep the withdrawal reserved. Record a settlement
   callback that arrives after a re-credit as a possible duplicate payout for investigation.
5. **Before a bank payout:**
   - check the beneficiary again;
   - check that the merchant's spendable balance covers the amount plus the estimated fee and VAT;
   - fix the destination at the moment the request is made;
   - have someone other than the requester approve it.

   The audit also found that a bank-holder name returned by Paga doesn't prove the account belongs
   to the verified user.
6. **Balances shown to users** came from capped history lists, so totals could be wrong as
   history grew. A wallet with no balance snapshot showed zero. *Rule: compute totals from full
   records, and show "balance unavailable" rather than 0.*

## Operations the example used (all sandbox, all [Unverified])

- Create subsidiary (virtual) accounts. NGN only, according to the example's notes. The example's
  notes record that Paga describes the merchant as the legal owner of these accounts, and that
  this is not escrow.
- Subsidiary funding and operation callbacks: `SUBSIDIARY_ACCOUNT_TOP_UP_COMPLETE`,
  `SUBSIDIARY_ACCOUNT_CHARGE_COMPLETE`, `SUBSIDIARY_ACCOUNT_TRANSFER_COMPLETE`, with `statusCode
  "0"` taken as success.
- Transfers between subsidiary accounts, with a stable reference.
- Business API: `getBanks`, `validateDepositToBank` (returns the account holder name),
  `depositToBank`, `accountBalance`, transaction status.
- USD collection via payment request and status. **Paused** in the example: see lesson 1.

## Questions to ask Paga before go-live

1. Written confirmation that your use case is allowed (for example a marketplace, holding
   balances, paying third parties), whose customer each account holder is, and how Paga performs
   KYC on them.
2. Which callbacks are signed, with which fields, and what retries and ordering guarantees they
   have.
3. Whether a repeated request reference is idempotent for transfers, charges and payouts.
4. How to confirm authenticated settlement: amount, currency, recipient and identity,
   especially for converted (USD→NGN) collections.
5. Payout statuses, reversal signals and how to match a reversal to a payout.
6. Fees and VAT on transfers and payouts, and limits.
7. Sandbox test data. The example's notes cite an Access Bank test account in Paga's money
   transfer docs. Check the current test data there.
