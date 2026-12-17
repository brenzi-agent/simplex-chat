# Questions

Open: Q3, Q17, Q20 and Q21. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q17, Q20 and Q21 were found in the reviews of the plan; the plan follows their recommendations until they are answered.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

## Q17. The times the mint keeps

The mint stores a spend with its key quarter, its redeemer key and its request reference (3-spec.md §5.1),
and a purchase with its creation time; U6 states that SimpleX Chat Ltd sees sales and redemptions in totals.

- **A. No time per credit.** Spends and issuances are stored without a time; R12 counts them per key quarter.
- **B. The day of each spend.** Spends are counted per day.
- **C. The time of each spend and issuance.**

Recommendation: A.

## Q20. The address of a service

A service is paid in a contact made through its short link (D13, D17).
A business address prepares a group chat for each customer (3-spec.md §1.3).

- **A. A contact address.** The service's chat is a direct chat, where its payment requests are payable.
- **B. A business address.** The service's chat is a group with the customer;
  payment requests in business chats are specified, with the members who may pay them.

Recommendation: A.

## Q21. The payments that count toward a service's monthly limit

Automatic payments stay within the monthly limit that the user sets for a service (R7).

- **A. Paid and pending payments of every kind.** Payments the user approved count as automatic ones do,
  so the limit bounds the month's spending at that service.
- **B. Automatic payments only.** Payments the user approved leave the limit for automatic payments unchanged.

Recommendation: A.
