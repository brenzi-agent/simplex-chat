# SimpleX Community Credits v1

## Problem

A paid service needs an account, an email address or a card on file, and links the person to what they do.
People who use SimpleX Chat because it has no user identifiers cannot pay for a service on the same terms.

## User stories

- **U1.** A user buys credits by card, Bitcoin or Monero on the web page, or in the app store,
  and the services where the credits are spent cannot learn who bought them.
- **U2.** A user pays a SimpleX service, such as the AI chatbot, $1 at a time from inside the chat.
- **U3.** A user approves each payment, or lets one service charge automatically up to a monthly limit.
- **U4.** A user sees the balance, when credits expire, and what each service charged.
- **U5.** A user is reminded before credits expire.
- **U6.** SimpleX Chat Ltd accepts each credit once and sees its sales and redemptions only in totals.
- **U7 (Q3).** A user sends credits to a contact as a gift in their chat;
  the contact accepts them and spends them as their own, or declines them.
- **U8.** A user returns the unspent credits of a purchase made on the web page within 14 days, and is refunded.
- **U9.** A user sees in a service's chat whether the service's bot runs a release verified in an AMD SEV-SNP TEE,
  bound to the user's own connection, and which AI provider releases the bot accepted.
- **U10.** A user with several devices adds them to a service's business chat, and any of the devices pays
  the service's requests there.

U7 and the parts marked Q3 are built once Q3 is answered.

Out of scope in v1: services of other operators; settlement on a blockchain;
credits sent to groups or requested from contacts.

## Product surface

![Credits screen, purchase, payment request in a chat with the TEE header and in a business chat, expiry reminder,
gift in a chat, TEE detail sheet with its explanation](images/1-01-screens.png)

1. **Community Credits** in Settings: one balance for all profiles, the date the oldest credits expire,
   Buy credits, Redeem code, the month's spending per service, automatic payments,
   the history of every profile, a hidden profile's entries as "Hidden profile" (D30), filtered by profile;
   on a web purchase of the last 14 days, Return unused credits, and on a store purchase of the last 14 days,
   a link to the store's refund page; when SimpleX Chat Ltd stops accepting credits,
   "Return them by <date>" with Return all credits (R18).
2. **Buy credits**: packs of $5, $10, $20 and $50, each with the date until which its credits are accepted,
   paid in the app store or on the web page.
3. **Payment request** in a service's chat: Pay $1, Not now,
   and automatic payment for this service up to a monthly limit;
   a payment shows "Pending" until the service confirms it (D23), and an automatic payment waiting to be sent
   shows "Pending" with "Pay now" (D32).
   In a contact of the service made without its link, the request shows "Connect through … to pay" (D17).
   In a business chat of the service, any member's device pays the request,
   and a request paid by another member shows "Paid by a member" (D33).
   In the chat of a service that sends TEE evidence, Pay is enabled only while the header shows "✓ TEE verified",
   and the request shows the header's state otherwise (D35).
4. **Reminder** in the chat list, 30 and 7 days before the oldest credits expire.
5. **Gift (Q3)** in a contact's chat: Send credits, $1, $2, $5, $10 or another amount up to the balance,
   from the newest credits. The giver's chat shows the gift with Withdraw until it is accepted;
   the contact's chat shows it with its expiry date, Accept and Decline.
6. **Checkout** on the web page: the date until which the credits are accepted, beside the price;
   "Deliver my credits at once", which the buyer ticks before paying; the code with a receipt to save.
7. **TEE header** in the chat of a service whose certificate states that it sends TEE evidence (D34),
   and of a contact that sends it, a business chat included: "✓ TEE verified" (D36),
   "Checking…" while new evidence is awaited, or "TEE not verified".
   A tap opens the detail sheet (D36): an explanation in plain words, then the release, its measurement,
   the AMD product and its security patch level, the AI provider releases that the bot accepted,
   the time of the check, the security code it is bound to, and "Check again". The explanation:
   - **What it shows.** AMD's processor confirms that the bot runs the release that SimpleX Chat Ltd published
     under this name, unmodified, with debugging off, in memory that the server's operator cannot read,
     and that this chat's encryption ends inside it. The AI provider releases that the bot uses
     are among those that SimpleX Chat Ltd listed for this release.
   - **What it does not show.** What the release's code does with your messages: that is in its published source.
     It assumes that the AMD processor and the keys that sign releases are not compromised.

## Flows

- **F1, buy on the web (U1):** choose a pack on badges.simplex.chat, with its expiry date →
  tick "Deliver my credits at once" → pay by card, Bitcoin or Monero →
  the page shows a code, its QR code and a receipt with the date to redeem it by →
  in the app, Community Credits → Redeem code → the credits are added to the balance.
- **F2, buy in the app (U1):** Community Credits → Buy credits → a pack → the store's payment sheet →
  "Adding credits…" → the new balance.
- **F3, pay a service (U2, U3):** the service asks for $1 in the chat →
  Pay $1, or automatic payment within the limit, "Pending" with "Pay now" until it is sent (D32) → "Pending" (D23) →
  the service confirms the payment and its balance.
  Without credits, Buy credits opens.
- **F4, expiry (U4, U5):** a reminder 30 and 7 days before the oldest credits expire →
  expired credits leave the balance and are listed in the history.
- **F5, gift (U7, Q3):** in a contact's chat, Send credits → an amount → Send → "You sent $5" →
  the contact sees "$5 from Alice" with Accept and Decline.
  Accept: the contact's app exchanges the credits at the mint → "Received $5", with their expiry date,
  or the part that the giver spent before → the giver sees "Accepted".
  Decline, or Withdraw by the giver before Accept: the giver's app exchanges the credits
  back into the giver's balance → both chats show "Declined" or "Withdrawn".
- **F6, return (U8):** Community Credits → a web purchase of the last 14 days → Return unused credits ($8) →
  the card that paid, or an address in the currency that paid, Bitcoin or Monero (D27) →
  the mint accepts the return, before any credit is sent (R24) → "Returning…, until <the end of the 14 days>" →
  "Returned, refund recorded" → "Refunded" once SimpleX Chat Ltd has paid it.
  Credits the app could not send by the end of the 14 days stay in the balance (D40).
  A store purchase shows the store's refund page instead.
- **F7, TEE header (U9):** the service's chat opens → "✓ TEE verified" → a tap → the detail sheet.
  The app asks the bot for new evidence before a day passes, and the header stays verified meanwhile (D45).
  After the connection's security code changes, the release statement's validity ends, a day passes
  without new evidence, the service's certificate names a new key, or "Check again":
  "Checking…" → the bot sends new evidence for a new random challenge → "✓ TEE verified", or "TEE not verified".
  A header that is not verified is checked again once a day.
  While the header is checking or not verified, Pay is disabled and the request shows the header's state;
  automatic payments wait while it is checking, for up to a day (D35).
- **F8, credits stop being accepted (U8, R18):** Community Credits shows "SimpleX Chat Ltd stops accepting credits;
  return them by <date>" → Return all credits → an address in Bitcoin or Monero → "Returning…" →
  "Returned, refund recorded" → "Refunded" once SimpleX Chat Ltd has paid it.
- **F9, a business chat (U10):** the user's device connects through the service's business address →
  a business chat with the service, which makes the user an admin → Add members →
  the user's other devices, connected as contacts of the first →
  the service asks for $1 in the chat → any device pays → the service confirms the payment to that device
  and tells the chat that the request is paid → the other devices show "Paid by a member".
  A device that paid at the same time keeps its credit in its balance (R26).
  A device without the service's proof shows "Checking the service…", asks the service for the proof,
  and then pays (R6).

## Principles and rules

| Id | Rule | Stories |
|---|---|---|
| R1 | A credit is worth $1. One denomination exists. | U1, U2 |
| R2 | A credit sold in calendar quarter q is accepted until the end of quarter q + 4. For a code from the web page, q is the quarter in which its payment settled, and the code is redeemed by the end of quarter q + 1 (D38); for a store purchase, q is the quarter in which the app hands its receipt to the mint (D39). | U1, U5 |
| R3 | The app spends its oldest credits first. | U4, U5 |
| R4 | The mint signs credits blindly: a redeemed credit cannot be linked to its sale. The app accepts the key quarter of a purchase only around the time of the purchase: for a store purchase, the quarters of the day before, the day and the day after; for a code, the current or the previous quarter, that of its payment. | U1, U6 |
| R5 | The mint accepts each credit once: as payment from a service of SimpleX Chat Ltd, in a return, or in the exchange of a gift (Q3). | U6, U7 |
| R6 | The app pays only services whose address is signed by a SimpleX key that the app holds, in a certificate that names the address: in a contact made through that address (D17), or in a business chat, to the service's member whose proof, signed by the certificate's service key, binds this device's connection with it (D33); a device without that proof asks the service for it. | U2, U10 |
| R7 | Every payment is approved by the user, or falls within that service's monthly limit, which counts the device's paid and pending payments of every kind to that service (D31). | U3 |
| R8 | Requests to the mint are one-off service requests through SMP servers. | U1, U2 |
| R9 | Credits are stored in the chat database; its export and migration preserve them. | U4 |
| R10 | The app reminds the user 30 and 7 days before the oldest credits expire. | U5 |
| R11 | The history of purchases, payments and gifts (Q3) is kept on the device only. | U4, U7 |
| R12 | The mint reports sales, redemptions, returns and the exchanges of gifts (Q3) as totals per signing key. | U6 |
| R13 (Q3) | On Accept, the recipient's app exchanges a gift's credits at the mint for new credits signed with the key of their quarter. | U7 |
| R14 (Q3) | A gift holds $1 up to the giver's balance, of the giver's newest credits, and is sent only in a direct chat; a gift larger than one message is shown as one item. | U7 |
| R15 (Q3) | A declined gift, or one withdrawn by the giver before Accept, is exchanged by the giver's app back into the giver's balance. | U7 |
| R16 | All profiles of the app share one balance; the history lists the purchases, payments and gifts (Q3) of every profile, hidden profiles included, labelled "Hidden profile" without their names (D30), and is filtered by profile. | U4 |
| R17 | The unspent credits of a purchase on the web page are returned within 14 days of its payment, once, and refunded to the card that paid, or, for a payment in Bitcoin or Monero, to an address the user gives in the same currency (D27); the app sends them before the end of those 14 days, and the mint accepts them until one day after that end, so that a batch sent before it and repeated after an error is accepted (D44); credits the app has not sent by then stay in the balance (D40); the refund is paid after that day; a store purchase is refunded by its store. | U8 |
| R18 | When SimpleX Chat Ltd stops accepting credits before they expire, services are no longer paid with them and the app disables Pay, the app shows the date until which they are returned, and the credits in the balance are returned until that date and refunded to an address the user gives. | U8 |
| R19 | The web page shows the expiry date before payment, takes payment after the buyer ticks "Deliver my credits at once", and gives a receipt with the date to redeem the code by; Buy credits in the apps shows the expiry date. | U1, U5 |
| R20 | The header shows "TEE verified" only for evidence whose report is signed by a VCEK that the ASK and the ARK of its AMD product certify, whose measurement a release statement signed by a SimpleX release key names, whose guest policy excludes debugging, and whose report data binds the security code of this connection, the release, the provider releases that the bot accepted (D24), each listed in the release statement (D25), and the service key that the service's certificate names (D45). | U9 |
| R21 | A new security code of the connection, the end of a release statement's validity, a day since the last verified evidence (D45), a new service key in the service's certificate, or "Check again" returns the header to "Checking…" until the bot sends new evidence; the app asks for new evidence before that day ends, and once a day while the header is not verified; the evidence that "Check again" asks for is bound to a new random challenge, and evidence without a challenge is accepted only before any evidence of the contact verified. A service whose certificate states that it sends evidence shows "Checking…" once connected, then "TEE not verified", until it sends some (D34). | U9 |
| R22 | A service any of whose certificates states that it sends TEE evidence, or that has sent verified evidence, is paid only while its header is verified: Pay is enabled only then, and automatic payments wait while the header is checking, for up to a day (D35). An app without the TEE check pays no service any of whose certificates states that it sends evidence (D43). | U3, U9 |
| R23 | The app sends nothing to AMD or to the AI providers: the bot sends its evidence in the chat, and verifies its providers inside its TEE (D24, D25, D26). | U9 |
| R24 | The app opens a return with the mint before it sends any credit. A credit that a service did not redeem, or that was in a return batch the mint refused, is kept in the balance and pays any service as it is (D29). | U2, U8 |
| R26 | In a business chat, one payment settles a request: the service tells the chat that the request is paid, and a credit that another member's device sent for it is kept in that device's balance and pays any service as it is (D33, D29). | U10 |
| R27 | A certificate of a service that sends no TEE evidence is valid for at most 90 days; the service renews it, and a service whose certificates have all expired is not paid until a new one arrives with its profile. A certificate of a service that sends TEE evidence has no end date: its service key is generated inside a TEE and held only by attested instances of the service, which pass it to each other (Q44), and the service is paid only while evidence of the last 24 hours over the chat's connection names that key; the app asks for new evidence before a day passes (D45). A new key of the service is listed by the mint before its certificate reaches the service's chats; when every instance stops at once, the service continues at a new address with a new key (Q43). | U2, U9 |

What each party learns:

| Party | Learns | Cannot learn |
|---|---|---|
| SimpleX Chat Ltd, as seller | The payment record: card holder, store transaction or crypto payment; the number of credits signed, their quarter and the time of the purchase; for a return, the number of credits returned and the refund's destination | Which spends a purchase funded, from the credits' signatures (R4) |
| A SimpleX service, such as the AI chatbot | Its contact's payments as they arrive, with their credits, quarters and times; in a business chat, which member's device paid; for a TEE service, when each device asks for new evidence, about once a day (D45) | The contact's purchases and balance; its other payments, beyond the next spend of a credit that the service did not redeem, which the mint's records show (D29) |
| SimpleX Chat Ltd, from the daily question whether returns are open | That an app with credits asks | Which app, purchase, return or profile asks: the request is unsigned and sent through SMP servers (R8, R18) |
| SimpleX Chat Ltd, as redeemer | A credit, its quarter, the service it paid and the time of its redemption or exchange; for a credit seen earlier without being spent, by a service that did not redeem it or in a refused return batch, the chat or the return where it was seen (D29) | Which payment it came from, from its signature (R4); who gave or received it; the app's network address |
| App stores and payment processors | That an account bought SimpleX Community Credits | How the credits were spent |
| The recipient of a gift (Q3) | The amount and the quarter of the gifted credits | The giver's balance and purchases |
| The giver of a gift (Q3) | Whether the gift was accepted or declined | The recipient's balance and how the credits are spent |
| Other members of a business chat | That a request of the service was paid; with one other member on the customer's side, which member paid, by elimination | Which member paid, among three or more members on the customer's side; any member's balance |
| Other contacts and groups | Nothing about credits | Whether the user holds any |
| AMD | Nothing about users: the app sends it no request (R23) | Which apps verify which bot |

## Threat model

What each party cannot do, and what it can still do (D37):

| Party | Cannot | Can still |
|---|---|---|
| SimpleX Chat Ltd, as seller and mint | Link a spent credit to its purchase by its signature (R4); place a purchase in a key quarter other than those of its time (R4); see a credit before it is spent (R4); see who gives credits to whom (R13, Q3); make the app pay without the user's approval (R7) | Narrow a spent credit to the purchases of its key quarter; match a purchase and a spend by their times while purchases are few, as a new user often pays soon after buying (D28); link the chat where a credit was seen without being spent, by a service that did not redeem it, to the chat or the return where it is spent next, and the credits of a refused return batch to the buyer, as such a credit is spent as it is (D29); link the chats where the credits of a return were seen without being spent to the return's refund address (R18); refuse credits or a return, though not the credits of a chosen user |
| The AI chatbot | Charge more than $1 a request without the user's approval or beyond the monthly limit (R7) | See each payment of its contacts with its time; with SimpleX Chat Ltd's mint and other services, find where a credit that it did not redeem is spent next (D29); take a payment and not serve the request |
| A contact presenting another service's profile | Receive a payment: the app pays only a contact whose certificate names the short link the user connected through (D13, D17) | — |
| A member of a business chat presenting the service's profile, or relaying its messages | Receive a payment: the app pays only the member whose proof, signed by the certificate's service key, binds this device's own connection with it, for a request received on that connection (D33) | — |
| A holder of a stolen SimpleX authority key or service key | Use the stolen key of a service that sends no TEE evidence after its certificates expire, at most 90 days after they were issued (R27); be paid with the key of a TEE service outside its TEE, as the app pays only while evidence of the last 24 hours binds that key to an attested release and to the chat's connection (D45) | Certify or present an impostor service and receive payments: with an authority key, until an app release replaces it; with the key of a service that sends no TEE evidence, until its certificates expire; with any service key, redeem at the mint the credits it holds, until the mint stops listing the key |
| A contact, as giver or recipient (Q3) | Follow the recipient's spending after the exchange (R13); request a payment (D13) | As giver, spend the gifted credits before the recipient accepts them; as recipient, learn the quarters in which the giver bought them |
| A buyer | Spend a credit twice (R5); return a spent credit (R17); fund two purchases with one store transaction or code; extend a credit's expiry by an exchange (R13, Q3) | — |
| SMP servers and network observers | Read or attribute payments, gifts and requests to the mint (R8) | See the times and sizes of encrypted messages, as for any SimpleX message |
| App stores and payment processors | See how the credits are spent | Know that an account bought credits, and when |
| A person with the device or its export | Read credits from the database without its passphrase (D9) | Spend the credits of an open copy of the database; see from the history that hidden profiles made payments (D30) |
| A quantum computer | Link a spent credit to its purchase by its signature (R4) | Forge credits of the key quarters still accepted, up to 15 months after their quarter began (D16) |
| The host and the cloud of the AI chatbot's bot | Run an image that no release statement names, or one with debugging, and show "TEE verified" (R20); supply a provider release that the statement does not list (D25) | Read the TEE's memory with physical access to the server's memory bus, as published attacks on SEV-SNP show, and with the service key and the connections taken that way be paid in those chats until their last evidence is a day old (D45); stop the bot; stop every instance of the bot at once, so that the service continues only at a new address, where its users connect again (Q43) |
| Edgeless Systems, as the operator of privatemode | Have the bot use a manifest that SimpleX Chat Ltd did not list, and show "TEE verified" (D25) | Change its service so that the bot can no longer verify it against the listed manifests, which stops the bot's answers until SimpleX Chat Ltd signs a statement with a new manifest; see what any AI provider sees: SimpleX Chat Ltd's API key, the bot's address, models, token counts and times |
| A holder of a stolen SimpleX release key | — | Sign a statement that names any image or provider release, and show "TEE verified" for it, until an app release replaces the key |
| A contact presenting the evidence of another connection | Show "TEE verified": the report data binds the security code of this connection (R20) | — |
| A contact presenting earlier evidence of this connection | Answer "Check again" with it: the report data binds the new challenge (R21) | — |
| A service whose certificate states TEE evidence | Show no TEE header by sending no evidence (R21, D34) | — |
| A contact without verified evidence of the current security code | Show "TEE verified" (R20) | — |

## System design

The mint is a part of simplex-store-service, which already sells supporter badges by card, Bitcoin, Monero
and in-app purchase, and answers one-off service requests over SimpleX.

```mermaid
flowchart TB
  W["badges.simplex.chat<br/>card · BTC · XMR"] -- code --> A
  S["App Store · Google Play"] -- receipt --> A
  A["SimpleX app<br/>wallet in chat core"] -- "service request:<br/>blinded credits + payment" --> M
  M["Mint: simplex-store-service<br/>SimpleX Chat Ltd · quarterly signing keys"] -- "blind signatures" --> A
  A -- "service request:<br/>return of unspent credits" --> M
  M -- "return recorded, refund status,<br/>date until which returns are open" --> A
  A -- "chat: credit for a payment request" --> B
  B["SimpleX service<br/>AI chatbot"] -- "service request:<br/>redeem credit" --> M
  M -- "redeemed or refused" --> B
  A -- "chat: gift of credits (Q3)" --> C
  C["Contact's app<br/>wallet in chat core"] -- "service request on Accept (Q3):<br/>gifted credits + blinded credits" --> M
  M -- "blind signatures" --> C
  C -- "chat: accepted or declined (Q3)" --> A
```

```mermaid
sequenceDiagram
  participant App
  participant Store as Store or web page
  participant Mint
  participant Bot as AI chatbot
  App->>Store: pay for a pack of N
  Store-->>App: receipt, or code from the web page
  App->>Mint: receipt or code, and N blinded credits
  Mint->>Mint: verify the payment once, sign with this quarter's key
  Mint-->>App: N blind signatures
  App->>App: unblind, verify, store in the wallet
  Bot->>App: payment request, $1
  App->>App: approval, or automatic within the limit
  App->>Bot: one credit
  Bot->>Bot: verify the signature with the quarter's public key
  Bot->>Mint: redeem the credit
  Mint-->>Bot: redeemed
  Bot-->>App: paid, with the balance at this service
```

A payment in a business chat (U10): each device checks the service's member over its own connection,
and one payment settles the request:

```mermaid
sequenceDiagram
  participant D1 as Device 1
  participant D2 as Device 2
  participant Bot as Service's member
  Bot->>D1: proof over the connection with device 1, signed by the service key
  Bot->>D2: proof over the connection with device 2, signed by the service key
  Bot->>D1: payment request, $1, to the chat
  Bot->>D2: payment request, $1, to the chat
  D2->>Bot: one credit, on the connection with device 2
  Bot->>Bot: redeem the credit at the mint
  Bot-->>D2: paid
  Bot->>D1: the request is paid
  D1->>D1: "Paid by a member"
```

A return (U8):

```mermaid
sequenceDiagram
  participant App
  participant Mint
  participant Support as SimpleX Chat Ltd support
  App->>Mint: return of a web purchase of the last 14 days and its destination, signed by its purchase key
  Mint-->>App: return opened, accepted until the end of the 14 days
  App->>Mint: the unspent credits, signed by the purchase key, before that end
  Mint->>Mint: spend each credit once, record the return and its destination
  Mint-->>App: returned, refund recorded
  Support->>Mint: refund paid to the card or the address, recorded
  App->>Mint: status of the return
  Mint-->>App: refunded
```

A gift (Q3):

```mermaid
sequenceDiagram
  participant Giver as Giver's app
  participant App as Contact's app
  participant Mint
  Giver->>App: gift: the newest credits, $1 up to the balance
  App->>App: the gift shown with Accept and Decline
  alt Accept
    App->>Mint: gifted credits and blinded credits
    Mint->>Mint: spend each gifted credit once, sign with the key of its quarter
    Mint-->>App: blind signatures, and the credits spent before
    App->>App: unblind, verify, store in the wallet
    App->>Giver: accepted
  else Decline
    App->>Giver: declined
    Giver->>Mint: gifted credits and blinded credits
    Mint-->>Giver: blind signatures
    Giver->>Giver: unblind, verify, store in the wallet
  else Withdraw by the giver, before Accept
    Giver->>Mint: gifted credits and blinded credits
    Mint-->>Giver: blind signatures
    Giver->>Giver: unblind, verify, store in the wallet
    Giver->>App: withdrawn
  end
```

The TEE header (U9): the bot's evidence, bound to the security code of this connection,
is checked by the app against the AMD roots and the SimpleX release keys that the app holds:

```mermaid
sequenceDiagram
  participant App
  participant Bot as AI chatbot's bot, in a SEV-SNP TEE
  participant FW as AMD SEV-SNP firmware
  Bot->>Bot: the connection's security code, the app's challenge, the release, the provider releases, its service key
  Bot->>FW: report request with their hash as report data
  FW-->>Bot: report signed by the VCEK
  Bot->>App: evidence: release statement, report, VCEK and ASK certificates, provider releases, service key
  App->>App: ARK, ASK, VCEK and report signatures, release statement, guest policy, listed provider releases, report data, certificate's key
  App->>App: header "✓ TEE verified" for 24 hours, or "TEE not verified"
  Note over App,Bot: new evidence asked for before the 24 hours end (D45)
  Note over App,Bot: new security code, statement ended, new service key or Check again, "Checking…", evidence requested with a new challenge
```

The header's states; a contact shows no header until it sends evidence,
unless its certificate states that it sends evidence (D34); Pay is enabled only in Verified (D35):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Checking: connected, the certificate states TEE evidence
  [*] --> Verified: evidence verifies
  [*] --> NotVerified: evidence fails
  Verified --> Checking: new security code, the release statement ends, a day since the last evidence, a new service key, or Check again
  Verified --> NotVerified: new evidence fails
  NotVerified --> NotVerified: a day passes, evidence requested again
  NotVerified --> Checking: a new service key, or Check again, evidence requested with a new challenge
  NotVerified --> Verified: new evidence verifies
  Checking --> Verified: new evidence verifies
  Checking --> NotVerified: new evidence fails, or none within a day
```

A credit's states; Gifted, Given, Offered, Declined and Exchanged belong to gifts (Q3):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Blinded: made by the app
  Blinded --> Held: signed
  Held --> Sent: payment approved, shown as pending (D23)
  Held --> Returning: return opened, within 14 days of a web purchase
  Returning --> Returned: accepted by the mint
  Returning --> Refused: spent before, Contact support
  Returning --> Held: return not opened, not sent by the end of the 14 days, or its batch refused (D29)
  Sent --> Redeemed: accepted by the mint
  Sent --> Refused: spent before or expired
  Sent --> Held: not sent, or not accepted by the service (D29)
  Sent --> Unconfirmed: no result by the end of quarter q + 4
  Held --> Expired: end of quarter q + 4
  Held --> Gifted: gift sent
  Gifted --> Given: accepted
  Gifted --> Exchanged: declined or withdrawn, exchanged by the giver
  [*] --> Offered: gift received
  Offered --> Exchanged: accepted, new credits held
  Offered --> Declined: declined
  Offered --> Refused: withdrawn or spent before
```

## Core types

Names are provisional; part 3 states the full declarations.

The mint's signing key of one calendar quarter, for RFC 9474 blind RSA signatures, and a credit in the app's wallet:

```haskell
data CreditKey = CreditKey
  { keyQuarter :: Quarter
  , publicKey :: RSAPublicKey
  , acceptedUntil :: UTCTime
  }

data Credit = Credit
  { keyQuarter :: Quarter
  , message :: ByteString
  , signature :: ByteString
  }
```

The app's request to the mint, with the payment that funds it, and the mint's answer:

```haskell
data IssueCredits = IssueCredits
  { keyQuarter :: Quarter
  , funding :: CreditFunding
  , blinded :: [BlindedMessage]
  }

data CreditFunding
  = FundingCode Text
  | FundingStore StorePayment

newtype IssuedCredits = IssuedCredits [BlindSignature]
```

A service's certificate in its profile, signed by a SimpleX authority key over its address, which it holds,
with an end date unless the service sends TEE evidence (R27, D45),
and its proof in a business chat, signed by the certificate's service key over one member connection,
sent when the connection is made, after a re-sync, and when a device asks for it:

```haskell
data ServiceCertificate = ServiceCertificate
  { authorityKeyIdx :: Int
  , link :: ShortLinkContact
  , teeEvidence :: Bool
  , serviceKey :: PublicKeyEd25519
  , validUntil :: Maybe UTCTime
  , signature :: Signature
  }

newtype ServiceProof = ServiceProof {signature :: Signature}
```

The service's request in the chat, the app's payment, the service's redemption at the mint,
and its notice to a business chat that a request is paid:

```haskell
data PaymentRequest = PaymentRequest
  { requestId :: SharedMsgId
  , amount :: Int
  , reason :: Text
  }

data Payment = Payment
  { requestId :: SharedMsgId
  , credits :: NonEmpty Credit
  }

data RedeemCredits = RedeemCredits
  { requestRef :: ByteString
  , credits :: NonEmpty Credit
  }

data RedeemResult
  = Redeemed
  | AlreadySpent
  | KeyExpired
  | BadSignature
  | NotRequested

newtype PaySettled = PaySettled {requestId :: SharedMsgId}
```

The app's return of unspent credits, opened with where the refund goes, then its credits,
each request signed by the purchase key:

```haskell
newtype OpenReturn = OpenReturn {refundTo :: RefundDestination}

newtype ReturnCredits = ReturnCredits {credits :: NonEmpty Credit}

data RefundDestination
  = OriginalPayment
  | CryptoAddress CryptoCurrency Text
```

Gifts (Q3): a gift in the chat, its further parts when it exceeds one message, its status,
and its exchange at the mint by the recipient's app on Accept, or by the giver's app after a decline or withdrawal:

```haskell
data Gift = Gift
  { amount :: Int
  , credits :: NonEmpty Credit
  }

data GiftPart = GiftPart
  { giftId :: SharedMsgId
  , credits :: NonEmpty Credit
  }

data GiftStatus
  = GiftAccepted
  | GiftDeclined
  | GiftWithdrawn

data ExchangeCredits = ExchangeCredits
  { credits :: NonEmpty Credit
  , blinded :: NonEmpty BlindedMessage
  }

data ExchangedCredits = ExchangedCredits
  { results :: NonEmpty RedeemResult
  , signatures :: [BlindSignature]
  }
```

The app's setting for one service chat, a contact or a business chat:

```haskell
newtype AutoPay = AutoPay {monthlyLimit :: Int}
```

The TEE evidence that a bot sends in the chat, the release statement signed by a SimpleX release key,
with the provider releases that the bot may use (D25), and the header's state in the app:

```haskell
data TeeEvidence = TeeEvidence
  { release :: SignedReleaseStatement
  , report :: ByteString
  , vcek :: ByteString
  , ask :: ByteString
  , providers :: [ProviderRelease]
  , serviceKey :: PublicKeyEd25519
  }

data ReleaseStatement = ReleaseStatement
  { releaseId :: Text
  , measurements :: NonEmpty ByteString
  , minTcb :: Map SevProduct Word64
  , providers :: [ProviderRelease]
  , validUntil :: UTCTime
  }

data ProviderRelease = ProviderRelease
  { provider :: Text
  , digest :: ByteString
  }

data TeeState
  = TeeChecking
  | TeeVerified VerifiedTee
  | TeeNotVerified TeeFailure
```

A credit holds no purchase reference, profile, contact or time beyond its quarter.
