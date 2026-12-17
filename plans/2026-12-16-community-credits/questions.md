# Questions

Open: Q3, Q17, Q20, Q21, Q22 and Q23. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q17, Q20 and Q21 were found in the reviews of the plan, Q22 and Q23 in the design of the TEE header (D22);
the plan follows their recommendations until they are answered.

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

## Q22. Payments to a service whose TEE is not verified

A service is payable when its certificate names the link the user connected through (D13, D17).
The TEE header shows whether the service's bot runs a verified release, bound to the user's connection (D22, D24).

- **A. Payments follow the certificate only.** The header and the payment request show the TEE state;
  automatic payments continue.
- **B. Automatic payments pause.** For a contact that has sent TEE evidence before,
  automatic payments wait while its header is not verified; a payment the user approves remains possible,
  and the request shows the TEE state.
- **C. Every payment waits.** A contact that has sent TEE evidence before is payable only while its header is verified.

Recommendation: B.

## Q23. The words of the TEE header

- **A. "TEE verified".** The header shows "✓ TEE verified"; the detail sheet names the release.
- **B. Plain words.** The header shows "✓ Private: verified"; the detail sheet names the TEE and the release.
- **C. An icon only.** The header shows a shield; its words are in the detail sheet.

Recommendation: A.
