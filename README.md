# Farm Link Salone – backend 

Farm Link Salone is a mobile marketplace that connects farmers in Sierra Leone with buyers. Farmers list their produce with real photos. Buyers order, pay by mobile money, track the delivery, get a receipt and tell the farmer when the goods arrive. Farm Link keeps 1.5% of every sale, taken from the farmer's payout, so the buyer pays nothing extra.

The app was built in Flutter Flow, with the Flutter Flow Cloud backend (PostgreSQL / Superbase), for the TECH307 Mobile Commerce Systems project at Limkokwing University, Sierra Leone.

About this code.\*\* Flutter Flow's AI app builder does not let you export or download an app's source code. This repository is our written version of the backend we asked Flutter Flow to build: the tables, the security rules and the server functions for orders and the 1.5% commission. It runs on any PostgreSQL / Superbase database and is tested (see below).

What is in this repository
superbase
migrations
001\_schema.sql      tables: profiles, farmers, products, orders, order items, commissions, payouts,
002\_security.sql    row level security: who can see and change what
003\_functions.sql   place\_order, update\_order\_status, confirm\_delivery, request\_withdrawal, resolve\_dispute
004\_seed.sql        starter data: 6 farmers, 25 products with their photo files, market prices
functions
shared commission's       the 1.5% rule, delivery fee, phone → log-in name, PIN check
shared commission.test.ts  unit tests (Deno)
shared rpc.ts              calls a database function as the signed-in user
place-order               Checkout → "Place order"
update-order-status        Accept, Decline, Dispatch, Cancel
confirm-delivery           Delivery report from the buyer
request-withdrawal         Farmer withdraws to mobile money
tests
  supabase\_stub.sql      stand-in for Supabase's auth schema (testing on plain PostgreSQL only)
  commission\_test.sql    end-to-end test: 25 checks
docs
  FlutterFlow\_build\_steps.md   the prompts we used to build the app in FlutterFlow
```

## How the 1.5% commission works

|Step|What happens|
|-|-|
|Buyer taps **Place order**|place\_order reads the real prices and stock, splits the cart into one order per farmer, then calculates **commission = round(subtotal × 0.015)** and **farmer payout = subtotal − commission**. The delivery fee is NLe 0 for pick-up, NLe 20 within the same district and NLe 45 to another district. The money is **held**, and the commission is **pending**.|
|Farmer accepts and dispatches|update\_order\_status. If the farmer declines or the buyer cancels, the buyer is refunded, the commission is cancelled and the stock goes back.|
|Buyer sends the delivery report with the 4-digit code|confirm\_delivery. **"All good"** releases the payment and marks the commission **earned** (added to FarmLink's total), and the payout moves into the farmer's wallet. **"Damaged"** or **"missing"** holds the money and opens a dispute for an admin.|
|Farmer withdraws|request\_withdrawal sends money from the wallet to Orange Money, Afrimoney or QMoney.|

**Example:** 3 × Red palm oil at NLe 140.

1. Subtotal: NLe 420
2. Delivery: NLe 45
3. The buyer pays NLe 465.
4. FarmLink earns NLe 6.
5. The farmer receives NLe 414.

**Security:** nobody can create or change orders, commissions, payouts or wallet amounts from the app; only these functions can. Signed-out users see nothing. Buyers see only their own orders. Farmers see only orders for their farm. Only the buyer can see the handover code. Only admins see the commission ledger.

## Sign-in: phone number and PIN, no email

Many farmers do not use email, so users type only a phone number and a 6-number PIN. Flutter Flow Cloud signs people in with an email and password, so the number becomes a hidden log-in name that users never see: '076 123 456' '76123456@farmlink.sl'. The PIN is the password. Email confirmation and guest accounts are turned off. SMS verification is planned for the launch.

## Run the tests

You need PostgreSQL 14 or newer.

bash
createdb farmlink
psql -d farmlink -f tests/supabase\_stub.sql  # only on plain PostgreSQL, not on Superbase
for f in supabase/migrations/ .sql; do psql -v ON\_ERROR\_STOP=1 -d farm link -f "$f"; done
psql -d farmlink -f tests/commission\_test.sql  # prints PASS for each of the 25 checks
deno test supabase/functions/\_shared/commission.test.ts


## Deploy to a Superbases project

bash
superbase link --project-ref <your-project>
superbase db push                       # runs the migrations in order
superbase functions deploy place-order update-order-status confirm-delivery request-withdrawal


Payments are **simulated** in the prototype. Each order gets a reference such as `OM-77821`. To connect a real mobile money provider, add its API key as a secret and call it from `place-order`.

## Test accounts (Flutter Flow app)

|Role|Phone|PIN|
|-|-|-|
|Buyer – Aminata Bangura|076 123 456|123456|
|Farmer – Mariama Kamara|077 654 321|654321|
|Admin|078 000 000|000000|

## Team

|Name|Student ID|Role|
|-|-|-|
|Joseph Robert Sumaila|905005710|Project manager|
|Saffie Ella Conteh|905005470|UI/UX designer|
|Joshua Samura|905006038|Flutter Flow builder|
|Judith Hazeley|905006508|Backend and data|
|Francess Glennis Jones|905006191|Testing and documentation|

## License

The code is released under the MIT license (see `LICENSE`). The product photos are not covered: some belong to the project group and others are from Wikimedia Commons under their own licenses (see the report's photo credits).

