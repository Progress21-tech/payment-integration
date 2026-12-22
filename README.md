# payment-integration

A reusable [Claude Code](https://code.claude.com) skill for building and reviewing payment
integrations. When you ask Claude to add a checkout, handle a webhook, issue refunds or prepare
payments for go-live, it follows these rules:

- verify payments on the server (status, reference, amount, currency, recipient);
- treat webhooks as a prompt to check, with signature checks, one-time storage, retries and
  safe handling of out-of-order events;
- prevent duplicate payments, and handle failed, cancelled, abandoned and reversed ones;
- make refunds safe (idempotency keys, a cap at the amount collected, look up before resending),
  record disputes, and reconcile;
- store money as integers in minor units, never floats;
- keep test and live keys and environments apart;
- work through a testing and go-live checklist.

It includes notes on **Paystack** and **Paga**, drawn from an example project (Kintovo) and
labelled by how well each claim is supported.

## What's in it

```
SKILL.md                                   rules and workflow (loaded when the skill is used)
references/choosing-a-flow.md              checkout, transfer, split, wallet, payout
references/money-and-ledger.md             integer money, fees, idempotent ledger
references/verification-and-webhooks.md    server-side checks, webhook pipeline, retries
references/payment-lifecycle.md            states, duplicates, failures, refunds, disputes, reconciliation
references/environments-and-go-live.md     test/live separation, test plan, go-live checklist
references/paystack.md                     Paystack notes and open questions
references/paga.md                         Paga notes, audit lessons and open questions
```

## Install

Claude Code loads skills from a folder containing `SKILL.md`.

For all your projects:

```bash
git clone https://github.com/Progress21-tech/payment-integration ~/.claude/skills/payment-integration
```

For one project only (commit it, so your team gets it too), from the project root:

```bash
git clone https://github.com/Progress21-tech/payment-integration .claude/skills/payment-integration
```

Then remove the nested `.git` folder if you are committing the skill into your project:

```bash
rm -rf .claude/skills/payment-integration/.git
```

Claude picks the skill up automatically when a task matches its description. You can also ask
for it by name, for example: "Use the payment-integration skill to review our webhook handler."

## How much to trust it

- Provider claims are labelled **[Spec]** (checked against the provider's published
  specification, with a date), **[Example code]** (from the example project, not confirmed by the
  provider) or **[Unverified]**.
- **Testing:** the example project tested these patterns **only against simulated providers in
  its own test suite**. Its records show no transaction against a real Paystack or Paga sandbox,
  and nothing has run live. Test every flow against your provider's sandbox before you rely on it.
- **Paga:** items marked [Spec] were checked against Paga's developer documentation (v1.5) on
  22 December 2026.
- **Paystack:** its documentation website refused automated access (a bot check), so the items
  marked [Spec] come only from Paystack's OpenAPI specification on GitHub. Paystack's webhook
  signature scheme and full status lists are still [Unverified].
- This is engineering guidance, not legal or regulatory advice. Holding or moving other people's
  money may need a licence or provider approval where you operate.

## What it does not contain

No keys, secrets, environment values, deployment URLs, personal data or business terms from the
example project. Kintovo is used only to illustrate patterns and mistakes.

## Updating

When you confirm a provider behaviour in its real sandbox or documentation, change the label to
**[Spec]** with the source and date, or correct the claim.
