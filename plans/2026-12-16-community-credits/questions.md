# Questions

Open: Q3, Q39 and Q40. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q39 and Q40 were found in the review of the plan; the plan follows their recommendations until they are answered.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

The recommendation follows the research that the owner commissioned for this question.

## Q39. A credit that a service or the mint saw without accepting it

Such a credit stays in the balance and pays any service (D29): a credit that a service answered `RRNotRequested`,
as the second of two devices paying one request in a business chat (D33), and a credit of a return batch
that the mint refused (3-spec.md §2.7). SimpleX Chat Ltd runs the services and the mint (D1, D13),
and the "who learns what" table of part 1 states that a service cannot learn its contact's other payments
and that the redeemer cannot learn which payment a credit came from.

- **A. Spent as it is.** The credit pays the next request as any held credit;
  part 1 states that SimpleX Chat Ltd can link the chat where the credit was seen to the chat where it is spent,
  and a refused return's credits to the buyer.
- **B. Exchanged first.** The app exchanges each such credit at the mint for a new blind-signed credit of its quarter
  (`STCExchangeCredits`) before it pays; the exchange moves from step 6 to steps 2 and 3, and step 6 reuses it.
  Part 1's table stays as it is.
- **C. Spent in the same chat only.** The credit pays only that chat's requests; this changes D29.

Recommendation: B.

## Q40. Payments before the TEE check is in the app

Steps 3 and 4 may ship before step 7 (3-spec.md §8). A service whose certificate states that it sends TEE evidence
is paid only while its header is verified (D35).

- **A. Not paid until step 7 is in the app.** Such a service is `SPTeeNotVerified` in an app without the check,
  and its requests are not paid.
- **B. Paid without the check until step 7.** An app without step 7 pays such a service by its certificate alone.

Recommendation: A.
