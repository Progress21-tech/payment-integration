# Test and live separation, testing, and go-live checklist

## Keeping test and live apart

- **Separate keys per environment**, held in the deployment's secret store. Never put keys in
  the repository, chat, tickets or logs. `.env.example` lists variable *names* only.
- **Check the key at start-up.** Where a provider marks test and live keys with a prefix
  (Paystack: **[Example code]** `sk_test_` and `sk_live_`), refuse a live key in a test
  environment and a test key in production.
- **An explicit enable flag per provider**, off by default. A missing flag means "disabled", not
  "use defaults".
- **Sandbox code refuses to run in production** unless a deliberate, documented switch is on.
  If you test in production with named testers, restrict every path that has an effect (UI,
  server actions, staff actions, background jobs, webhooks) to those testers, and fail closed
  when the switch is off.
- **Separate webhook URLs and secrets** per environment. A test webhook must never update live
  data. Reject webhooks on a route whose provider is disabled (return 404).
- **Separate databases.** Don't point a preview or staging deployment at the production database
  with test keys.
- Make the base URL depend on the environment, and make the live base URL impossible to select
  until live use has been approved, for example a code path that throws until a separate
  configuration change.
- A readiness screen should check that each required setting is present and well-formed (without
  calling the provider), and show exactly what is missing.

## Testing

### Automated (no network)

Use a fake provider server inside the test process, and fail the test if any other host is
called. Cover at least:

- [ ] A successful payment is confirmed through verify; the redirect alone changes nothing.
- [ ] Invalid, missing and malformed signatures are rejected and not stored.
- [ ] The same webhook delivered twice has one effect.
- [ ] A redelivery after a failed first processing is processed, not dropped.
- [ ] An event stored but never finished is picked up by the retry sweep.
- [ ] Out-of-order events (failed after success, success after abandoned) end in the right state.
- [ ] Amount, currency, reference or recipient mismatch → held, holding-account entry, not paid.
- [ ] Pending changes nothing; failure allows a new attempt; abandoned has a grace period.
- [ ] A late success on an old attempt is caught before a new attempt is created.
- [ ] A second success on a paid item → duplicate, held and refundable.
- [ ] Provider downtime: nothing lost, the same attempt completes later.
- [ ] Partial then full refund; over-refund refused; concurrent refund requests send once.
- [ ] An uncertain refund is looked up, never re-sent blindly.
- [ ] Reconciliation reads every page and reports differences without changing records.
- [ ] Money helpers: exact parsing, no floats, rounding rule, currencies never mixed.
- [ ] Sandbox clients, webhooks and permissions refuse to act in production.
- [ ] Live keys are refused in test, and test keys in production.

**Limit:** these prove your logic, not compatibility with the provider. In the example project,
every provider test was of this kind.

### Provider sandbox (manual, with evidence)

For each enabled flow, run it against the provider's real sandbox and keep the references,
webhook deliveries, ledger entries and reconciliation result:

- [ ] Success, failure, pending and abandoned, using the provider's test cards or accounts.
- [ ] Webhook signature verified on a real delivery, with the header and scheme you coded.
- [ ] Split or recipient fields actually present in the verify response.
- [ ] Partial and full refund, and the refund status lifecycle.
- [ ] Payout: success, failure and reversal, if offered in the sandbox.
- [ ] A duplicate-reference request, to see the provider's actual behaviour.
- [ ] Interrupted flows: close the browser mid-checkout, drop a webhook, time out a call.
- [ ] Reconciliation against the sandbox's transaction list.

Record any difference between the sandbox's behaviour and your assumptions, and update the
provider reference.

## Go-live checklist

**Provider and legal**
- [ ] Written confirmation from the provider that your use case (marketplace, split, wallet,
      payouts) is allowed on your account.
- [ ] Questions about the webhook scheme, statuses, refunds, settlement and fees answered in writing.
- [ ] Legal advice on licensing, holding funds, terms, refunds and data protection.
- [ ] Terms and privacy notice describe the payment flow and the providers.

**Configuration**
- [ ] Live keys only in the production secret store; preview and staging still use test keys.
- [ ] Live webhook URL registered, HTTPS, signature secret set; test webhook not pointing at
      production.
- [ ] Provider IP allow-lists configured, where the provider requires them (for example for your
      outgoing calls).
- [ ] Feature flags reviewed; sandbox-in-production switch off; test settings and test records
      removed or isolated.

**Operations**
- [ ] Retry sweep, scheduled status checks and reconciliation jobs running and monitored.
- [ ] Alerts for holds, mismatches, duplicates, uncertain refunds and reconciliation items.
- [ ] Runbook: who resolves holds, refunds, disputes and reversals, and how.
- [ ] Approval by a second person for payouts and for manual corrections.
- [ ] A small live transaction run end to end, then refunded and reconciled, before opening to users.
- [ ] A way to turn off live payments quickly without a deploy.
