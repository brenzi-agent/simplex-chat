# Questions

Open: Q3, Q17, Q20 to Q26 and Q28 to Q38. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q17, Q20, Q21, Q24 to Q26 and Q28 to Q38 were found in the reviews of the plan,
Q22 and Q23 in the design of the TEE header (D22); the plan follows their recommendations until they are answered.
Q35, Q36 and Q38 concern the times of credits; R25 and the parts of part 3 marked with them follow their answers.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

The recommendation follows the research that the owner commissioned for this question.

## Q17. The times the mint keeps

The mint stores a spend with its key quarter, its redeemer key and its request reference (3-spec.md §5.1);
U6 states that SimpleX Chat Ltd sees sales and redemptions in totals.

- **A. No time per credit.** Spends and issuances are stored without a time or a day; R12 counts them per key quarter.
- **B. The day of each spend.** Spends are counted per day.
- **C. The time of each spend and issuance.**

Recommendation: A. Q35 includes this question: each of its options keeps spends and issuances
without a time, as A does here, and Q35 B keeps the other credit records by day (R25).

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

## Q32. The return of credits kept for a service contact

A credit that a service did not accept is kept for that contact (R24, Q30): it pays only that contact's later requests,
also after the contact is deleted, when it pays nothing (3-spec.md §2.1).

- **A. Never returned.** A return of a purchase (R17) and a return when SimpleX Chat Ltd stops accepting credits (R18)
  leave such credits out.
- **B. Returned with the purchase.** A return of a purchase takes them, and its refund names
  the credits kept for that contact together with the purchase.
- **C. Returned only when SimpleX Chat Ltd stops accepting credits.** A return of a purchase leaves them out;
  the return of R18 takes them, also those of a deleted contact.

Recommendation: C.

## Q33. A hidden profile's entries in the shared history

All profiles share one balance, and the history lists the entries of every profile, hidden profiles included (D14).
Each entry names its profile (3-spec.md §4.4).

- **A. "Hidden profile", without the name.** The history shows a hidden profile's entries under that label,
  and its filter lists them under the same label.
- **B. The profile's name.** The history shows the hidden profile's name with its entries.
- **C. Shown once the profile is unlocked.** A hidden profile's entries are left out of the history
  until the profile is unlocked; this changes D14.

Recommendation: A.

## Q34. The end of a return

A return opens with the mint before any credit is sent (R24), and the app sends the credits
in batches when it runs (3-spec.md §2.7).

- **A. Until the end of the 14 days from the payment.** The mint accepts the credits of a return
  until the end of the same 14 days within which the return opens; credits the app has not sent by then
  stay in the balance.
- **B. 24 hours after the return opens.** The mint accepts the credits of a return for 24 hours from its opening;
  credits the app has not sent by then stay in the balance.

Recommendation: A.

## Q35. The times of purchases and spends that SimpleX Chat Ltd keeps

A purchase is paid through a payment processor or a store, which records it.
A service receives each payment in its chat, and redeems its credits at the mint (3-spec.md §3.2).

- **A. Redemption in batches.** The service accepts a credit against the compiled keys and its own record
  of spent credits, answers at once, and redeems at the mint at fixed times; "Pending" ends when the service
  accepts the payment (D23); a credit presented at two services is refused at the later batch, after one served it.
- **B. Immediate redemption, and days only at the mint.** The mint keeps the records and the metrics of credits
  by UTC day: purchases and returns with their day, spends without a day, and counts of closed days (R25).
- **C. Immediate redemption, with times.** The credit records keep times, as the badge records do,
  and part 1 states no rule about times.

Recommendation: B. It includes Q17 A.

## Q36. The times that a SimpleX service keeps

A service receives each payment in its chat (3-spec.md §2.6). The chat core keeps received messages 30 days
with their times, and the bot core keeps a redemption for each payment.

- **A. Days only, as at the mint.** The bot core keeps its redemptions by UTC day, with the credits' message hashes
  and the mint's answer once done, and deletes each payment message once its redemption is written (R25).
- **B. The mint only.** R25 binds the mint; the service keeps its payments with their times,
  and part 1 states so.

Recommendation: A.

## Q37. The payment accounts of credit invoices

The store service takes payments for badges and for names on separate accounts (3-spec.md §5.1).

- **A. The badges' accounts.** A new invoice kind `credits` uses the `[btcpay]` and `[stripe]` accounts of badges.
- **B. The names' accounts.** Credit invoices use the `[names]` accounts.
- **C. Their own accounts.** A new `[credits]` section names the accounts of credit invoices.

Recommendation: A.

## Q38. What R25 covers

R25 keeps the mint's credit records, logs and metrics by UTC day (Q35).

- **A. Values, logs and metrics.** No stored value, log line or metric of credits holds a time finer than a day;
  SQLite stores spends in key order.
- **B. Also the order of rows.** The credit tables are kept in a separate PostgreSQL database cluster,
  so that their rows hold no order of writing.

Recommendation: A.
