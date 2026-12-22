# Storing money safely

## Integers in the minor unit

- Store every amount as an **integer count of the currency's minor unit** (kobo for NGN, cents
  for USD), next to an explicit currency code. Use a 64-bit integer column (`BIGINT`) or a
  decimal type with scale 0. In JavaScript, use `BigInt` for arithmetic.
- **Never use floating point** for money: not in storage, parsing or arithmetic.
  `Math.round(19.99 * 100)` happens to work, but other values and sums drift.
- Keep a **currency registry** with each currency's number of decimal places and whether it is
  enabled for payments. Refuse unknown or disabled currencies.

```ts
// Parse a decimal string exactly. Reject what you can't represent; never round silently.
function parseMinor(text: string, decimals: number): bigint {
  const m = /^(\d+)(?:\.(\d+))?$/.exec(text.trim());
  if (!m) throw new Error(`Not a valid amount: ${text}`);
  const frac = m[2] ?? "";
  if (frac.length > decimals) throw new Error(`At most ${decimals} decimal places`);
  return BigInt(m[1]) * 10n ** BigInt(decimals) + BigInt(frac.padEnd(decimals, "0") || "0");
}

// Basis points with half-up rounding, integers only.
function applyBps(amount: bigint, bps: bigint): bigint {
  return (amount * bps * 2n + 10_000n) / (10_000n * 2n);
}
```

## Reading amounts from providers

- Many providers send integer minor units (Paystack: **[Spec]** amounts are in kobo for NGN).
  Read them with a strict integer check, and reject non-integers or unsafe values:

```ts
function readMinor(v: unknown): bigint | null {
  if (typeof v === "number" && Number.isSafeInteger(v)) return BigInt(v);
  if (typeof v === "string" && /^-?\d{1,18}$/.test(v)) return BigInt(v);
  return null; // treat as a mismatch, not as zero
}
```

- If a provider sends **major units or formatted strings** ("1,500.00"), parse the string with
  `parseMinor` after removing thousands separators. Don't go through `Number`. If the field is
  part of a signature or hash, **verify against the raw string first** and normalise afterwards.
  (Paga: **[Spec]** subsidiary-operation callbacks send `amount` as a string with commas, which
  must not be converted before hashing.)
- If you must send a JavaScript `number` to a provider, convert from `BigInt` only after checking
  it is within `Number.MAX_SAFE_INTEGER`.

**Lesson from the example project:** some Paga callback and USD paths converted amounts with
`Math.round(amount * 100)` on floats. Its audit flagged this as a medium-severity issue to replace with
exact decimal parsing.

## Fees

- Calculate fees with integer basis points and one documented rounding rule (for example half-up).
- Save the **fee rate in force when the agreement or order was made**, so a later rate change
  doesn't alter what is owed.
- If the recipient must receive the full amount, check *before charging* that your share
  covers the provider's expected fee. After the payment, compare the actual fee with the
  estimate and hold the payment if it is larger.

## Recording money movements (a ledger)

Even a small project benefits from an append-only record of money movements:

- **Double entry:** each journal's debits equal its credits, **per currency**. Never offset NGN
  against USD.
- **Idempotent postings:** each journal has a unique key derived from the business event (for
  example `payment:<reference>:collected`). Replaying an event inserts nothing new.
- **Holding (suspense) account:** money that arrived but doesn't match what you expected (wrong
  amount, unknown reference) goes here until a person resolves it.
- The ledger shows that your bookkeeping is consistent. It does **not** show that the external
  input was correct. That is what reconciliation is for (see `payment-lifecycle.md`).
