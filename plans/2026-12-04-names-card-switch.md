# Names sold without card payments

Card payments for names may not open with the presale, 11 December 2026. Bitcoin and Monero open at the presale and the sale either way. One service instance sells badges by card at badges.simplex.chat and names at api.simplex.domains, with one `[stripe]` section.

## Decisions

| | Decision |
|---|---|
| D1 | `[names] card_payments`, on by default, read at start. Off: names are not sold by card; badges are. |
| D2 | Off: an order of a name by card and a waiting order's change to card answer `503 provider_unavailable`, the answer without `[stripe]`. |
| D3 | Off: the queue passes over card orders waiting since before the switch, without invoices; their pages say that Card is unavailable. |
| D4 | Card invoices made before the switch stay payable; webhooks, the poller and cancels reach Stripe. |
| D5 | `GET /api/config` answers `names.cardPayments`: the setting on and `[stripe]` set. |
| D6 | The page offers Card only while `names.cardPayments` is true, or absent. |
| D7 | A checkout's method that the page does not offer becomes the first offered method that is not unavailable. |

## Mechanics

Service, simplex-chat:

```haskell
-- StoreService.Config.NamesConfig: added
nCardPayments :: Bool

-- StoreService.Web.Names.Orders
nameProvider :: NamesConfig -> [Provider] -> ServicePaymentMethod -> Maybe Provider
nameProvider NamesConfig {nCardPayments} providers = \case
  SPMCard _ | not nCardPayments -> Nothing
  method -> providerFor providers method

-- StoreService.Web.Server.NamesSite: added
cardPayments :: Bool -- nCardPayments && isJust stripe
```

| Site | Before | After |
|---|---|---|
| `nameInvoiceHandler`, a waiting order and a change of method | `providerFor` | `nameProvider` |
| `createAtProvider`, an order invoiced at once | `providerFor` | `nameProvider` |
| `invoiceWaiting`, the queue | `providerFor` | `nameProvider` |
| `nextWaiting`, `testersDue`, the queue's selection | every waiting order | card orders only while `nameProvider` takes card |
| badges' `createInvoiceHandler`, cancels, webhooks, the poller | `providerFor`, `providerNamed` | unchanged |

Page, simplex.domains:

| Module | Change |
|---|---|
| `config.ts` | `NamesSite.cardPayments: boolean`, true when absent |
| `screens/checkout.ts` | `offeredMethods(cardPayments)`, `offeredMethod(checkout, cardPayments)` |
| `views/checkout.ts` | the checkout's method made an offered one as the page opens; the offered radios |
| `views/order.ts` | `methodRadios` over the offered methods, on Check your order and on a waiting order's page; a waiting card order's page says that Card is unavailable |
| `dev/mock/service.ts` | `/control/card-payments {"on"}`: the config answer, and card orders refused `503 provider_unavailable` |

```mermaid
flowchart LR
  C["GET /api/config"] --> P{"names.cardPayments"}
  P -- "true or absent" --> M3["Card, Bitcoin, Monero"]
  P -- "false" --> M2["Bitcoin, Monero"]
  O["card order"] --> S{"card_payments and [stripe]"}
  S -- "on and set" --> I["card invoice"]
  S -- "otherwise" --> R["503 provider_unavailable"]
  R --> F["the page: Card unavailable, Bitcoin chosen"]
  W["waiting card order"] --> Q{"card_payments and [stripe]"}
  Q -- "on and set" --> I
  Q -- "otherwise" --> P["passed over by the queue; its page: Card unavailable"]
```

## Tests

| Rule | Test |
|---|---|
| D1 | `card_payments` on, off, on when absent, another value refused |
| D2 | a card order refused with no provider call and nothing written, a Bitcoin order invoiced; a waiting card order and a change to card refused |
| D3 | two waiting card orders passed over, the order after them invoiced; a tester's card order passed over, invoiced with the setting on |
| D1 | a badge sold by card with the setting off |
| D5 | `/api/config` with the setting off, without `[stripe]`, and on with `[stripe]`; fixture `config-card-payments-off` |
| D6, D7 | page unit tests of the offered methods and the checkout's method; a browser test with the mock's switch off |
