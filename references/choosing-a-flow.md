# Choosing a payment flow

Pick the flow before writing code. Each flow decides who holds the money, what you must verify
and which licences or provider approvals you may need.

## Questions to answer first

1. **Who pays, who receives, and who holds the money in between?** If your platform holds
   other people's money, even briefly, that may be regulated. Get legal advice for your country.
   Don't assume a provider's API makes it allowed.
2. **When is the money owed?** At order, at delivery or on approval of work.
3. **What happens on a dispute?** Who decides, and where is the money while they decide?
4. **Which currencies are really supported for collection and payout?** Being able to price in a
   currency is not the same as being able to collect or pay out in it.
5. **What does the provider confirm, and how?** You need an authenticated way to confirm the
   status, amount, currency and recipient for every flow you enable.

## Common flows

| Flow | How it works | What you must handle | Watch out for |
|---|---|---|---|
| **Hosted checkout** | You create a transaction with your reference. The customer pays on the provider's page and is redirected back. | Verify on the server after the redirect and on the webhook. Abandoned checkouts. Late success after you showed "failed". | The redirect proves nothing. A saved checkout link can still be paid later. |
| **Bank transfer or virtual account** | The customer transfers to an account number. The provider notifies you. | Matching a deposit to a customer or order. Over- and underpayments. Deposits with no matching order. | Amounts arrive as whatever the customer sent. Keep a holding account for money you can't match. |
| **Split or subaccount payment** | One charge is divided between your account and a recipient's at settlement. | Verify the split recipient, not only the amount. Who pays the provider fee. Refunds on split payments. | "Collected" is not "paid out to the recipient". Confirm settlement separately. |
| **Wallet / stored balance** | Each user has a balance at the provider, and you instruct transfers between them. | Balances come from the provider, not your own arithmetic. Reservations for pending withdrawals. | Holding funds may need a licence. Get written confirmation from the provider of the use you plan. |
| **Payout (bank transfer)** | You instruct the provider to send money to a verified bank account. | Bank-account ownership check. Approval by someone other than the requester. Status lookups. Reversals. | A non-final status is not proof that the money came back. Never re-send because a response was lost. |

## Allow only one way to pay each order

If you support more than one flow, record **which flow is used for each payable item** when it
is created, and enforce that in every code path: normal, staff or admin, and retry jobs. Take a
per-item lock while creating a payment record and check that no record exists for another
flow. A global "payment mode" setting alone is not enough: records created before a switch keep
going.

## Example (Kintovo)

The example project supported two models, one active at a time:

- **Pay after approval:** Paystack hosted checkout with a split to the professional's
  subaccount.
- **Wallet:** Paga virtual accounts, with transfers between them and reviewed withdrawals.

Its audits found that staff and retry paths bypassed the "one model at a time" check. The fix was a
per-milestone lock that checks for the other model's records in every path.
