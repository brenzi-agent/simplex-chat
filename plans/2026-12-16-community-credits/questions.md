# Questions

Q3 is open. Each answered question is a decision in [2-decisions.md](2-decisions.md):
Q7 D14, Q8 D15, Q9 D17, Q10 D16, Q11 D18, Q12 D19, Q13 D20, Q14 D21.
Q7 to Q14 were found while part 3 was drafted; Q11 to Q13 concern gifts.

## Q3. May users send credits to each other?

Open. Gifts are step 6 of the order of work (3-spec.md §8), so steps 1 to 5 do not wait for the answer.

- **A. No.** Credits leave a wallet only as payments to services; step 6 is dropped.
- **B. Yes, as gifts in a chat.** Step 6 is built as D18 to D20 decide:
  a gift takes the newest credits, holds up to the whole balance, and is accepted or declined by the recipient.

## Q7. One balance per profile, or one per app?

Credits are kept in the chat database (D9), which holds several profiles, hidden profiles among them.
Part 1 does not say whose credits they are.

- **A. Per profile.** A purchase and its credits belong to the profile that made it;
  a hidden profile's spending is shown only inside that profile.
  A user with several profiles keeps several balances.
- **B. Per app.** One balance for all profiles; one history lists the payments of every profile,
  hidden ones included, unless it is filtered by profile.

Recommendation: A. Hidden profiles stay hidden, as badges are per profile already.

## Q8. Apps older than the compiled signing keys

Credit keys are compiled into the apps, so that every user is given the same key for a month (3-spec.md §1.2).
An app version holds the keys of 24 months from its release.

- **A. 24 months.** An app more than about two years old cannot buy credits until it is updated;
  credits it holds stay spendable until they expire.
- **B. 36 months.** The same, a year later, with 12 more keys held by the mint from the start.

Recommendation: A.

## Q9. Paying a service the user did not connect to through its short link

A service is recognized by a certificate over the short link the user connected through (D13, 3-spec.md §1.3).
The link is stored when the contact is created (`conn_short_link_to_connect`, Store/Shared.hs:435),
as the name check reads it (Commands.hs:2509-2512).
A contact made by a direct message from a group (Store/Groups.hs:3295, 3388) or through a full link
has no short link, so it cannot be verified.

- **A. Not payable.** The payment request is shown with "Connect through @privateai.simplex to pay";
  the connection through the short link is a second contact of the same service.
- **B. Verified by the link in the profile.** The certificate is checked against `contactLink` of the profile
  (Types.hs:740), which the contact itself sends; a profile copied with its link and certificate verifies as well.

Recommendation: A. A service publishes only its short link and its name.

## Q10. What the credit signatures withstand

Blind RSA signatures of RFC 9474 are unlinkable against any attacker, a quantum one included,
when the message holds entropy unknown to the signer (§7.3); a quantum computer forges them (§7.7).
A credit key is accepted for at most 13 months (R2).

- **A. RSA-3072, and a post-quantum scheme added before 2031.** A forgery needs a quantum computer
  while the key is accepted; the mint refuses spends beyond the credits issued under a key month.
  A credit is 384 bytes; a request with funding holds 8 blinded messages.
- **B. RSA-2048.** A credit is 256 bytes, the size of Privacy Pass tokens (RFC 9578, token type 2).
- **C. RSA-3072 and a post-quantum blind signature on each credit, such as PoMFRIT (VOLE-in-the-Head with UOV).**
  A forgery needs both schemes broken. A credit grows by 4.3 KB, each monthly key by 46.6 KB,
  and the 24 compiled keys by 1.1 MB; the scheme has no standard and no Haskell implementation.

Recommendation: A.

## Q11. Which credits a gift takes

A gift keeps the month of its credits, so their expiry, through the exchange at the mint (R13).
This and Q12 and Q13 apply when Q3 is answered B.
Payments take the oldest credits first (R3).

- **A. The newest.** The contact receives credits that expire latest; the giver keeps the credits that expire first.
- **B. The oldest, as payments.** A gift can expire days after it arrives; its item shows the date.

Recommendation: A.

## Q12. How much one gift holds

A gift is one chat message; ten credits take about 6 KB of the 13,380 bytes of a message
with post-quantum encryption (Protocol.hs:1011-1012, Internal.hs:2640).

- **A. $1 to $10.** The send sheet offers $1, $2, $5 and $10.
- **B. Up to the balance.** A gift above $10 is sent in several messages and shown as one item,
  which adds a gift identifier and the grouping of its parts.

Recommendation: A.

## Q13. Refusal of a gift

The recipient's app exchanges a gift at the mint when it saves the gift (3-spec.md §3.3),
and the giver's credits are `gifted`, a final state (§2.1).

- **A. Accept or Decline.** The gift item shows Accept and Decline; the recipient's app contacts the mint on Accept.
  Decline is sent to the giver, whose app exchanges the gifted credits for its own wallet.
  The giver can withdraw a gift not yet accepted by the same exchange; a later Accept is answered `RRAlreadySpent`.
  This adds one chat event and a pending state on both sides.
- **B. Accepted on arrival.** A recipient who refuses the credits sends them back as a gift.
  A gift to a contact who never opens the app is spent by neither person and expires.

Recommendation: A.

## Q14. The purchases among which a spent credit hides

A credit names its key month (3-spec.md §1.2), so SimpleX Chat Ltd, as seller and as the AI chatbot,
can narrow a spend to the purchases of that month, and by time to those just before it.

- **A. Monthly keys.** A spend hides among the month's purchases;
  a credit expires 12 to 13 months after its purchase (D4, R2).
- **B. Quarterly keys.** The sets are three times larger; a credit expires 12 to 15 months after its purchase,
  and a release holds 8 keys.

Both leave the narrowing by time, which is the larger while sales are few.

Recommendation: A.
