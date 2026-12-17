# Questions

Open: Q3, Q17, Q20 to Q26 and Q28 to Q31. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q17, Q20, Q21, Q24 to Q26 and Q28 to Q31 were found in the reviews of the plan,
Q22 and Q23 in the design of the TEE header (D22); the plan follows their recommendations until they are answered.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

The recommendation follows the research that the owner commissioned for this question.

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
- **B. Automatic payments pause.** For a contact with a TEE header, automatic payments wait while it is checking,
  for up to a day, and are left to the user's Pay while it is not verified; a payment the user approves
  remains possible, and the request shows the TEE state.
- **C. Every payment waits.** A contact that has sent TEE evidence before is payable only while its header is verified.

Recommendation: B.

## Q23. The words of the TEE header

- **A. "TEE verified".** The header shows "✓ TEE verified"; the detail sheet names the release.
- **B. Plain words.** The header shows "✓ Private: verified"; the detail sheet names the TEE and the release.
- **C. An icon only.** The header shows a shield; its words are in the detail sheet.

Recommendation: A.

## Q24. A service that sends no TEE evidence

The header is shown for a contact that has sent TEE evidence (R21, 3-spec.md §2.8).

- **A. "TEE not verified" without evidence.** A service's certificate states whether the service sends TEE evidence
  (`teeEvidence`, 3-spec.md §1.3); such a service shows "Checking…" and then "TEE not verified" until it sends some,
  and Q22 applies to it.
- **B. No header without evidence.** A service that sends none shows no header, and its payments follow its certificate.

Recommendation: A.

## Q25. The quarter of a code's credits and the start of its 14 days

A code from the web page is paid in one quarter and may be redeemed in a later one (D7, R2, R17, R19).

- **A. The payment anchors both.** A code's credits take the quarter in which its payment settled,
  the code is redeemed by the end of the next quarter, and the 14 days of a return count from the settlement.
- **B. The redemption anchors both.** A code's credits take the quarter of their redemption,
  and the 14 days count from it; D7, R2 and R19 then state the redemption.
- **C. A short code.** The code expires 24 hours after the end of its payment's quarter.

Recommendation: A.

## Q26. The hosts of a service's TEE

The app accepts reports signed by a VCEK, the key of one AMD chip (3-spec.md §1.6).

- **A. Hosts whose reports a VCEK signs.** Bare-metal hosts with SEV-SNP guests;
  a report signed by a VLEK fails with `TFSigningKey`.
- **B. Also hosts whose reports a VLEK signs.** Step 7 adds AMD's VLEK certificate chain and its rules,
  so that hosts that sign with a VLEK, such as AWS EC2, are accepted.

Recommendation: A.

## Q28. The currency of a refund of a crypto payment

A code paid in Bitcoin or Monero is refunded to an address that the user gives (D7, R17);
the mint knows the currency that paid (3-spec.md §1.4).

- **A. The currency that paid.** A Bitcoin payment is refunded in Bitcoin and a Monero payment in Monero;
  the app asks for an address in that currency.
- **B. Either currency.** The user chooses Bitcoin or Monero for the refund.

Recommendation: A.

## Q29. A payment request while its automatic payment waits

An automatic payment waits to be sent while the service's links are checked, its TEE header is checking,
or the app is not running (3-spec.md §2.5).

- **A. "Pending", with "Pay now".** The request shows "Pending"; "Pay now" sends the waiting payment at once.
- **B. Pay until it is sent.** The request shows Pay, as without automatic payment, until the payment is sent.

Recommendation: A.

## Q30. A credit that the mint or a service saw without accepting it

A service answers `RRNotRequested` for a credit that it does not redeem (3-spec.md §1.5, §2.6),
and the mint answers each batch of a return, which it may refuse (§2.7).

- **A. Spent only to the same party.** A credit that a service did not accept pays only that contact's later requests;
  a return opens with the mint before any credit is sent, and credits sent in a return are not spent again.
- **B. Lost.** Such a credit is not spent again: $1 for each.
- **C. Held for any payment.** Such a credit returns to the balance and pays any service.

Recommendation: A.

## Q31. The quarter of a store purchase's credits

A store purchase's credits take the quarter in which the app hands its receipt to the mint (R2, 3-spec.md §2.4);
the app accepts a quarter within 24 hours of the hand-over (R4).

- **A. The quarter of the hand-over.** A receipt handed over days after the store's payment, in the next quarter,
  gives credits of that quarter.
- **B. The quarter of the store's purchase date.** The mint reads the date from the verified receipt,
  and the app's window for the quarter follows that date.

Recommendation: A.
