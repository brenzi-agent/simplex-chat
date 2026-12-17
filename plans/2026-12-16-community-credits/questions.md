# Questions

Open: Q3, Q16, Q17 and Q18. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q16 to Q18 were found in the review of the plan; the plan follows their recommendations until they are answered.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

## Q16. What the credits screens show of a service's verification

The product surface of the AI chatbot's chat showed "✓ TEE verified" in its header;
part 1 defines a service by its certificate (D13, D17).

- **A. The certificate only.** The credits screens show the payment request and its state;
  the chatbot's own plan defines what its chat header shows.
- **B. The chatbot's verification too.** This plan specifies what the header shows and how the app checks it.

Recommendation: A.

## Q17. The times the mint keeps

The mint stores a spend with its key quarter, its redeemer key and its request reference (3-spec.md §5.1),
and a purchase with its creation time; U6 states that SimpleX Chat Ltd sees sales and redemptions in totals.

- **A. No time per credit.** Spends and issuances are stored without a time; R12 counts them per key quarter.
- **B. The day of each spend.** Spends are counted per day.
- **C. The time of each spend and issuance.**

Recommendation: A.

## Q18. A payment without a result

A payment is sent to the service, which answers with `x.pay.result` after the mint answers it (3-spec.md §3.2).

- **A. Pending until the result.** The credit leaves the balance and the request shows "Pending";
  a payment without a result by the end of its credit's acceptance is listed as unconfirmed.
- **B. Back to the balance after a timeout.** The credit returns to the balance after a set time,
  and a later result marks it spent.

Recommendation: A.
