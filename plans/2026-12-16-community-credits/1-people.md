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

U7 and the parts marked Q3 are built once Q3 is answered.

Out of scope in v1: services of other operators; settlement on a blockchain;
credits sent to groups or requested from contacts.

## Product surface

![Credits screen, purchase, payment request in a chat, expiry reminder, gift in a chat](images/1-01-screens.png)

1. **Community Credits** in Settings: one balance for all profiles, the date the oldest credits expire,
   Buy credits, Redeem code, the month's spending per service, automatic payments,
   the history of every profile, filtered by profile.
2. **Buy credits**: packs of $5, $10, $20 and $50, paid in the app store or on the web page.
3. **Payment request** in a service's chat: Pay $1, Not now,
   and automatic payment for this service up to a monthly limit.
4. **Reminder** in the chat list, 30 and 7 days before the oldest credits expire.
5. **Gift (Q3)** in a contact's chat: Send credits, $1, $2, $5, $10 or another amount up to the balance,
   from the newest credits. The giver's chat shows the gift with Withdraw until it is accepted;
   the contact's chat shows it with its expiry date, Accept and Decline.

## Flows

- **F1, buy on the web (U1):** choose a pack on badges.simplex.chat → pay by card, Bitcoin or Monero →
  the page shows a code and its QR code → in the app, Community Credits → Redeem code →
  the credits are added to the balance.
- **F2, buy in the app (U1):** Community Credits → Buy credits → a pack → the store's payment sheet →
  "Adding credits…" → the new balance.
- **F3, pay a service (U2, U3):** the service asks for $1 in the chat →
  Pay $1, or automatic payment within the limit → the service confirms the payment and its balance.
  Without credits, Buy credits opens.
- **F4, expiry (U4, U5):** a reminder 30 and 7 days before the oldest credits expire →
  expired credits leave the balance and are listed in the history.
- **F5, gift (U7, Q3):** in a contact's chat, Send credits → an amount → Send → "You sent $5" →
  the contact sees "$5 from Alice" with Accept and Decline.
  Accept: the contact's app exchanges the credits at the mint → "Received $5", with their expiry date,
  or the part that the giver spent before → the giver sees "Accepted".
  Decline, or Withdraw by the giver before Accept: the giver's app exchanges the credits
  back into the giver's balance → both chats show "Declined" or "Withdrawn".

## Principles and rules

| Id | Rule | Stories |
|---|---|---|
| R1 | A credit is worth $1. One denomination exists. | U1, U2 |
| R2 | A credit sold in calendar quarter q is accepted until the end of quarter q + 4. | U1, U5 |
| R3 | The app spends its oldest credits first. | U4, U5 |
| R4 | The mint signs credits blindly: a redeemed credit cannot be linked to its sale. | U1, U6 |
| R5 | The mint accepts each credit once: as payment from a service of SimpleX Chat Ltd, or in a gift's exchange (Q3). | U6, U7 |
| R6 | The app pays only services whose address is signed by a SimpleX key that the app holds. | U2 |
| R7 | Every payment is approved by the user, or falls within that service's monthly limit. | U3 |
| R8 | Requests to the mint are one-off service requests through SMP servers. | U1, U2 |
| R9 | Credits are stored in the chat database; its export and migration preserve them. | U4 |
| R10 | The app reminds the user 30 and 7 days before the oldest credits expire. | U5 |
| R11 | The history of purchases, payments and gifts is kept on the device only. | U4, U7 |
| R12 | The mint reports sales, redemptions and exchanges as totals per signing key. | U6 |
| R13 (Q3) | On Accept, the recipient's app exchanges a gift's credits at the mint for new credits signed with the key of their quarter. | U7 |
| R14 (Q3) | A gift holds $1 up to the giver's balance, of the giver's newest credits, and is sent only in a direct chat; a gift larger than one message is shown as one item. | U7 |
| R15 (Q3) | A declined gift, or one withdrawn by the giver before Accept, is exchanged by the giver's app back into the giver's balance. | U7 |
| R16 | All profiles of the app share one balance; the history lists the purchases, payments and gifts of every profile, hidden profiles included, and is filtered by profile. | U4 |

What each party learns:

| Party | Learns | Cannot learn |
|---|---|---|
| SimpleX Chat Ltd, as seller | The payment record: card holder, store transaction or crypto payment; the number of credits signed and their quarter | Where and when those credits are spent |
| SimpleX Chat Ltd, as redeemer | A credit, its quarter and the time it is redeemed or exchanged; the service it paid | Which payment it came from; who gave or received it; the app's network address |
| App stores and payment processors | That an account bought SimpleX Community Credits | How the credits were spent |
| The recipient of a gift (Q3) | The amount and the quarter of the gifted credits | The giver's balance and purchases |
| The giver of a gift (Q3) | Whether the gift was accepted or declined | The recipient's balance and how the credits are spent |
| Other contacts and groups | Nothing about credits | Whether the user holds any |

## Threat model

| Party | Prevented | Remains |
|---|---|---|
| SimpleX Chat Ltd, as seller and mint | A spent credit linked to its purchase (R4); a credit seen before it is spent; who gives credits to whom (R13); a payment without the user's approval (R7) | A spent credit names its key quarter (D21); timing, while sales are few; credits refused, though not those of a chosen user (D1) |
| The AI chatbot | A payment beyond $1 a request without approval or the monthly limit (R7) | Its contacts' payments and their key quarters; with the sales records, the narrowing of the row above |
| An impostor service | A payment to a contact whose certificate does not name the short link the user connected through (D13, D17) | A stolen authority key, until an app release replaces it |
| A contact, as giver or recipient (Q3) | The recipient's spending followed after the exchange (R13); a payment request (D13) | Credits spent by the giver before Accept, or exchanged by the recipient after Decline (R15); the amount and key quarters of a gift |
| A buyer in bad faith | A second spend (R5); a second purchase from one store transaction or code; an expiry extended by an exchange | A store refund after spending, at most $50 a purchase (D6, D7) |
| SMP servers and network observers | Payments, gifts and requests to the mint read or attributed (R8) | The traffic of any SimpleX message |
| App stores and payment processors | How the credits are spent | That an account bought credits |
| A person with the device or its export | Credits read from the database without its passphrase | Credits in an open database (D9); the history of hidden profiles (D14) |
| A quantum computer | A spent credit linked to its purchase (R4) | A forgery for a key still accepted (D16, R2) |

## System design

The mint is a part of simplex-store-service, which already sells supporter badges by card, Bitcoin, Monero
and in-app purchase, and answers one-off service requests over SimpleX.

```mermaid
flowchart TB
  W["badges.simplex.chat<br/>card · BTC · XMR"] -- code --> A
  S["App Store · Google Play"] -- receipt --> A
  A["SimpleX app<br/>wallet in chat core"] -- "service request:<br/>blinded credits + payment" --> M
  M["Mint: simplex-store-service<br/>SimpleX Chat Ltd · quarterly signing keys"] -- "blind signatures" --> A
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

A credit's states; Gifted, Given, Exchanged, Offered and Declined belong to gifts (Q3):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Blinded: made by the app
  Blinded --> Held: signed
  Held --> Sent: payment approved
  Sent --> Redeemed: accepted by the mint
  Sent --> Refused: spent before or expired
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
  { funding :: CreditFunding
  , blinded :: [BlindedMessage]
  }

data CreditFunding
  = FundingCode Text
  | FundingApple Text
  | FundingGoogle Text Text
  | FundingInvoice InvoiceId

newtype IssuedCredits = IssuedCredits [BlindSignature]
```

The service's request in the chat, the app's payment, and the service's redemption at the mint:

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

newtype RedeemCredit = RedeemCredit Credit

data RedeemResult
  = Redeemed
  | AlreadySpent
  | KeyExpired
  | BadSignature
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

The app's setting for one service contact:

```haskell
newtype AutoPay = AutoPay {monthlyLimit :: Int}
```

A credit holds no purchase reference, profile, contact or time beyond its quarter.
