# Questions

Open: Q3, Q25, Q26, Q31, Q34 and Q37. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q25, Q26, Q31, Q34 and Q37 were found in the reviews of the plan; the plan follows their recommendations
until they are answered.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

The recommendation follows the research that the owner commissioned for this question.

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

## Q31. The quarter of a store purchase's credits

A store purchase's credits take the quarter in which the app hands its receipt to the mint (R2, 3-spec.md §2.4);
the app accepts a quarter within 24 hours of the hand-over (R4).

- **A. The quarter of the hand-over.** A receipt handed over days after the store's payment, in the next quarter,
  gives credits of that quarter.
- **B. The quarter of the store's purchase date.** The mint reads the date from the verified receipt,
  and the app's window for the quarter follows that date.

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

## Q37. The payment accounts of credit invoices

The store service takes payments for badges and for names on separate accounts (3-spec.md §5.1).

- **A. The badges' accounts.** A new invoice kind `credits` uses the `[btcpay]` and `[stripe]` accounts of badges.
- **B. The names' accounts.** Credit invoices use the `[names]` accounts.
- **C. Their own accounts.** A new `[credits]` section names the accounts of credit invoices.

Recommendation: A.
