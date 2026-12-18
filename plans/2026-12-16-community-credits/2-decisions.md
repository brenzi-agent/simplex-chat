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
- **D27 (Q28).** A refund of a payment in Bitcoin or Monero is paid in the currency that paid. 17 Dec 2026, plan page.
- **D28 (Q35).** A service redeems each credit at the mint when it is paid,
  and the mint keeps the times of credit purchases, returns and spends as it keeps those of badges.
  18 Dec 2026, conversation.
- **D29 (Q30, Q39).** A credit that a service did not redeem, or that the mint saw in a refused return,
  returns to the balance and pays any service as it is, without an exchange. 18 Dec 2026, conversation.
- **D30 (Q33).** The shared history shows the entries of a hidden profile as "Hidden profile", without its name.
  18 Dec 2026, conversation.
- **D31 (Q21).** All paid and pending payments to a service count toward its monthly limit. 18 Dec 2026, conversation.
- **D32 (Q29).** A request whose automatic payment waits shows "Pending" with "Pay now". 18 Dec 2026, conversation.
- **D33 (Q20).** A service may use a contact address or a business address.
  In a business chat, any member on the customer's side may pay a request, and one payment settles it.
  18 Dec 2026, conversation.
- **D38 (Q25).** A code's credits take the quarter in which its payment settled; the code is redeemed
  by the end of the next quarter, and the 14 days of a return count from the payment. 18 Dec 2026, conversation.
- **D39 (Q31).** A store purchase's credits take the quarter in which the app hands its receipt to the mint.
  18 Dec 2026, conversation.
- **D40 (Q34).** The mint accepts the credits of a return until the end of the 14 days from the payment.
  18 Dec 2026, conversation.
- **D41 (Q37).** Credit invoices are paid to the badges' payment accounts, as a new invoice kind.
  18 Dec 2026, conversation.
- **D44 (Q42).** For one day after the end of the 14 days, the mint accepts the credits of a return batch
  that the app first sent before that end. 18 Dec 2026, conversation.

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
- **D25.** SimpleX Chat Ltd pins the privatemode manifests and the Tinfoil releases that the bot accepts:
  a signed release statement lists their hashes, the bot uses only those, and the app accepts evidence
  only with those. 18 Dec 2026, conversation.
- **D26.** Tinfoil is verified inside the bot's TEE. 16 Dec 2026, private AI evaluation page.
- **D34 (Q24).** A service's certificate states whether the service sends TEE evidence;
  such a service shows "Checking…" and then "TEE not verified" until verified evidence arrives.
  18 Dec 2026, conversation.
- **D35 (Q22).** A service that sends TEE evidence is paid only while its TEE header shows verified.
  18 Dec 2026, conversation.
- **D36 (Q23).** The header shows "✓ TEE verified"; a tap on it opens a sheet that explains what the verification
  means and names the release. 18 Dec 2026, conversation.
- **D42 (Q26).** The bot runs on hosts whose SEV-SNP reports are signed by a VCEK, from an image that the bot's
  release statement measures; a report signed by a VLEK is refused. 18 Dec 2026, conversation.
- **D43 (Q40).** An app without the TEE check does not pay a service whose certificate states that it sends
  TEE evidence. 18 Dec 2026, conversation.
- **D45 (Q41).** A service that sends TEE evidence is paid only while its TEE evidence of the last 24 hours
  verifies and binds the service's key to the attested release; SimpleX Chat Ltd signs no certificate daily.
  18 Dec 2026, conversation.

## The plan's text

- **D37 (Q19).** The threat model of part 1 states what each party can still do, beside what it cannot.
  18 Dec 2026, conversation.
