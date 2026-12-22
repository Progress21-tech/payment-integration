# Server-side verification and webhooks

## Verify every payment on the server

After a redirect, a webhook or a scheduled check, call the provider's **authenticated status
endpoint** with your reference, and compare the result with what you stored when you created the
attempt:

| Check | If it fails |
|---|---|
| Reference returned equals your reference | Refuse. Don't let another transaction confirm this order. |
| Status maps to "succeeded" | Leave it pending, or apply failed/abandoned (see lifecycle). |
| Amount equals the expected amount (integer minor units) | **Hold for review.** Put the reported amount in a holding account. Don't mark it paid. |
| Currency equals the expected currency | Hold for review. Never record a foreign amount as your currency. |
| Split or payout recipient equals the expected recipient | Hold for review. A missing recipient field is a mismatch, not a pass. |

```ts
const reported = await provider.verify(attempt.reference);
if (reported.reference !== attempt.reference) throw new Error("Reference mismatch");
if (reported.state === "SUCCEEDED") {
  const ok = reported.amountMinor === attempt.amountMinor
    && reported.currency === attempt.currency
    && (!attempt.recipient || reported.recipient === attempt.recipient);
  if (!ok) return holdForReview(attempt, reported); // never "paid"
  return markSucceeded(attempt, reported);          // locked, state-checked transaction
}
```

Map unknown provider statuses to **pending**, never to success or failure.

## Webhooks

### 1. Verify the signature against the raw body

- Read the body as **raw text or bytes before parsing JSON**. Re-serialising changes the bytes and
  breaks the signature.
- Compute the expected signature with the provider's documented algorithm and key, and compare
  with a **constant-time** comparison of equal-length buffers.
- Check the header's format (length, hex) before comparing. Reject a missing or malformed header
  with 401 and **don't store the event**.
- Put a limit on body size.

```ts
import { createHmac, timingSafeEqual } from "node:crypto";
function verifyHmacSha512Hex(raw: string, header: string, key: string) {
  if (!/^[0-9a-f]{128}$/i.test(header)) return false;
  const expected = createHmac("sha512", key).update(raw).digest();
  const given = Buffer.from(header, "hex");
  return given.length === expected.length && timingSafeEqual(given, expected);
}
```

Signing schemes differ per provider, and for Paga per endpoint. See the provider references.
If the provider documents **no signature** for an event, treat that event as untrusted: use it only
as a prompt to call the authenticated status API, and never take amounts from it.

### 2. Store the event once

- Save `(provider, eventId)` with a **unique constraint**, plus the event type, your reference and a
  hash of the payload. Don't store raw payloads that contain personal data unless you need them
  and have a retention policy.
- If the provider sends no event ID, use a hash of the raw body. That identifies an exact
  redelivery. **[Example code]** The example project does this for Paystack.
- On a unique-constraint conflict, the event is a redelivery:
  - If the first copy was **processed**, return 200 and do nothing.
  - If the first copy **failed or never finished** (a crash after storing), process it again
    now. Otherwise the provider's retry is wasted.

### 3. Process by re-checking the provider

- Look up your record by reference, call the provider's verify or fetch endpoint, and apply that
  result through the state machine. The event body only tells you *which* record to check.
- Because the outcome comes from the provider's current status, **out-of-order events**
  (failed after success, refund before charge) and **duplicates** end in the same state.
- Every side effect (ledger posting, notification, outbox job) has an idempotency key derived from
  the business event, so applying it twice adds nothing.

### 4. Respond correctly

| Situation | Response |
|---|---|
| Bad signature | 401, not stored |
| Malformed body | 400 |
| Duplicate of a processed event | 200 |
| Unknown reference | 200, flag for review (the provider retrying won't help) |
| Your processing failed | 5xx, so the provider retries, **and** your own retry job picks it up |

Don't rely on the provider's retries alone. Their schedule and limits are often undocumented.

### 5. Retry sweep

Run a scheduled job that re-processes events marked failed, and events stored but not processed
after a few minutes. Process oldest first. One failing event must not stop the others.

### 6. Scheduled status checks

Some payments never produce a webhook (lost delivery, a misconfigured URL). For each open attempt,
schedule a status check (for example after 15 minutes) through a transactional outbox, so
nothing depends on the webhook arriving.

## Classify provider errors

| Error | Retry? |
|---|---|
| Timeout, network error, 5xx | Retry later **with the same reference**, after a status lookup for money-moving calls |
| 429 rate limited | Retry after the provider's wait time |
| Other 4xx | Don't retry unchanged. Record it and show a clear message. |

Log each call (provider, operation, path without the query string, your reference, HTTP status,
duration), but **never bodies, headers or secrets**. If logging fails, the financial operation
must still go ahead.
