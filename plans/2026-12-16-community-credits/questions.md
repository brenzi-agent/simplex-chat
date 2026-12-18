# Questions

Open: Q3, Q41 and Q42. Each answered question is a decision in [2-decisions.md](2-decisions.md).
Q41 and Q42 were found in the review of the plan; the plan follows their recommendations until they are answered.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

The recommendation follows the research that the owner commissioned for this question.

## Q41. Do service certificates expire?

A service is paid when a certificate, signed by a SimpleX authority key, names its address and its service key
(D13, 3-spec.md §1.3). The apps hold the authority keys, which an app release replaces.

- **A. Yes, with a signed expiry.** A certificate is valid for at most 90 days and names its end in its signature;
  the service sets a new one before it ends, and a service key that SimpleX Chat Ltd stops certifying
  is accepted until its certificates end (R27).
- **B. No.** A certificate is valid until an app release replaces the authority key that signed it,
  and part 1 states so for a service key.

Recommendation: A.

## Q42. A return batch sent before the deadline and repeated after it

The mint accepts the credits of a return until the end of the 14 days from the payment (D40).
The app sends no new batch in the last hour before that end, and sends a batch again after a transient error
or a restart (3-spec.md §2.7).

- **A. One more day for a batch first sent before the end.** The mint accepts a return's new spends
  until a day after the end; as the app sends no new batch in the last hour, only a batch numbered before the end
  is sent then, and a batch cut by a network loss or a suspension of the app completes.
- **B. Exactly the end of the 14 days.** A batch repeated after the end is refused, and its credits stay
  in the balance.

Recommendation: A.
