# Questions

Open: Q3 and Q17. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q17 was found in the review of the plan; the plan follows its recommendation until it is answered.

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
