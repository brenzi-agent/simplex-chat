# Decisions

## Model

- **D1.** SimpleX Chat Ltd sells the credits, keeps the only database of issued and spent credits,
  and is the only party that accepts them as payment. Version 1 uses no blockchain. 16 Dec 2026, conversation.
- **D2.** The credits are named SimpleX Community Credits. The first service that accepts them is an AI chatbot.
  16 Dec 2026, conversation.

## Credits

- **D3.** A credit has one fixed denomination: $1. 16 Dec 2026, conversation.
- **D4.** A credit expires about 12 months after its purchase. 16 Dec 2026, conversation.
- **D5 (Q6).** Credits are shown in dollars everywhere; an app store shows the local price of a pack.
  16 Dec 2026, plan page.
- **D6 (Q5).** Credits are sold in packs of $5, $10, $20 and $50. 16 Dec 2026, plan page.
- **D7 (Q4, Q15).** Unused credits are refunded only when they are returned unspent within 14 days of their purchase,
  or when SimpleX Chat Ltd stops accepting them before they expire.
  The web page shows the expiry date before payment, asks the buyer to confirm that the credits are delivered at once,
  and confirms the purchase with a receipt. 17 Dec 2026, plan page.
- **D9 (Q2).** Credits are kept only in the chat database; its export and migration preserve them.
  16 Dec 2026, plan page.
- **D14 (Q7).** All profiles of an app share one balance; the history lists the payments of every profile,
  hidden profiles included, and is filtered by profile on request. 17 Dec 2026, plan page.
- **D15 (Q8).** An app release holds the public signing keys of the 24 months from its release.
  17 Dec 2026, plan page.
- **D16 (Q10).** Credits are signed with the blind RSA signatures of RFC 9474 and 2048-bit keys.
  17 Dec 2026, plan page.
- **D21 (Q14).** Credits are signed with one key per calendar quarter;
  a credit sold in quarter q is accepted until the end of quarter q + 4. 17 Dec 2026, conversation.

## Purchase

- **D10.** Credits are bought on the web page badges.simplex.chat and by in-app purchase. 16 Dec 2026, conversation.
- **D11.** On iOS, credits are App Store consumables that expire, with the expiry reminders shown in the app.
  16 Dec 2026, conversation.

## Payment

- **D12.** A service asks for payment in the chat; the user approves each payment
  or turns on automatic approval for that service. 16 Dec 2026, conversation.
- **D13 (Q1).** The app pays only services of SimpleX Chat Ltd whose address is signed by a SimpleX key
  that the app holds. 16 Dec 2026, plan page.
- **D17 (Q9).** The app pays a service only in a contact made through the service's short link;
  in another contact of the service, the payment request directs the user to connect through that link.
  17 Dec 2026, plan page.
- **D22 (Q16).** The chat of a service shows whether its TEE is verified;
  this plan specifies what the chat header shows and how the app checks the attestation. 17 Dec 2026, plan page.
- **D23 (Q18).** A payment without a result shows "Pending": its credit leaves the balance,
  and a payment without a result by the end of its credit's acceptance is listed as unconfirmed.
  17 Dec 2026, plan page.

## Gifts

Gifts are built once Q3 is answered.

- **D18 (Q11).** A gift takes the giver's newest credits. 17 Dec 2026, plan page.
- **D19 (Q12).** A gift holds up to the giver's whole balance; a gift larger than one message
  is sent in several messages and shown as one item. 17 Dec 2026, plan page.
- **D20 (Q13).** The recipient accepts or declines a gift. A declined gift returns to the giver,
  and the giver can withdraw a gift that is not yet accepted. 17 Dec 2026, plan page.

## The AI chatbot's TEE

- **D24.** The app verifies the TEE of the AI chatbot's bot, bound to the security code of the user's connection;
  the bot verifies its AI providers inside its TEE. 16 Dec 2026, private AI evaluation page.
- **D25.** The bot accepts the privatemode manifest that Edgeless Systems publishes; SimpleX Chat Ltd does not pin it.
  16 Dec 2026, private AI evaluation page.
- **D26.** Tinfoil is verified inside the bot's TEE. 16 Dec 2026, private AI evaluation page.
