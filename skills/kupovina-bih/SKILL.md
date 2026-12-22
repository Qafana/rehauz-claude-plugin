---
name: kupovina-bih
description: Use when someone wants to buy a new product in Bosnia and Herzegovina or asks what it costs there, in KM - the cheapest shop, what to buy within a budget, how a sale price compares with the prices rehauz recorded, or the same product in other BiH web shops (e.g. "najjeftiniji TV 55 do 750 KM", "koju veš mašinu uzeti do 600 KM", "je li ovo stvarno sniženje"). Not for used items, used cars, real estate or shops outside BiH.
---

# Shopping in Bosnia and Herzegovina

The rehauz tools hold the prices of new products in several hundred BiH web shops, in KM, read once a day: `search_products`, `find_same_product`, `price_history`, `list_shops`. Every offer links to the shop's own product page, where the person buys.

Beside them: `phone_contract` gives the mobile operators' offers of a phone on a 12 or 24 month contract, with the phone's lowest price in BiH web shops; `import_cost` works out what an order from a web shop abroad costs delivered in BiH, with customs duty and VAT; `car_import_cost` works out what a car bought abroad costs once through customs and homologated in BiH; `fuel_prices` and `price_list` hold fuel prices and published price lists (ski passes, building materials, electricity, water, transport, new cars' list prices at their importers and more), each price with its source's date.

## 1. Search the way BiH shops title products

- Shop titles are in Bosnian, Croatian or Serbian. Search with the brand and model, or the local word for the product: "televizor" or "TV", "veš mašina", "usisivač", "frižider", "aku bušilica".
- A broad request ("najbolji TV 55 do 750 KM"): search the product type with its key size or feature, with the budget as `max_price_km`, then the two or three likeliest models by their exact names or model codes.
- A model code is the most precise query ("55PUS8400"). If a code with a region suffix ("/12", "/EU") finds nothing, try it without.
- `in_stock_only` when the person needs it now.
- The cheapest one of a kind ("najjeftiniji usisivač do 300 KM"): the product type as the query, the budget as `max_price_km`, and `sort` "price", which lists the products whose titles say every word cheapest first.
- A link to a BiH shop's product page, or a barcode: `find_same_product`.
- Nothing found: try the other words for it (TV and televizor, perilica and veš mašina) before saying so.

## 2. Make sure it is the same product

Before calling two offers the same, compare:

- the full model code: 8200 and 8400 are different TVs, 128 GB and 256 GB different phones;
- a kit or the bare tool: "solo", "bez baterije" or "body" against the set with battery and charger;
- the colour and the version, when the person cares.

When offers differ in one of these, say so next to the price.

## 3. The crossed-out price

A crossed-out price (`old_price_km`) is the shop's own claim. `price_history` with the offer's `offer_id` gives the lowest price rehauz recorded in the last 30 and 90 days and ever. rehauz's records start on 19 November 2026: say how far back they go. Its `summary` says what they show in words: one recorded price means the price has not changed since rehauz first read the offer, and a crossed-out price above every price it recorded is said as such. The same product's price in the other shops shows what they ask. A few weeks of records cannot prove a discount false: say what they show, not more.

## 4. The answer

- First the cheapest offer that fits: the shop, the price in KM, stock (in stock, not in stock, or not stated by the shop), the date the price was read, and the link to the product's page.
- Then one or two alternatives worth knowing: the cheapest one in stock, or a better model for a little more.
- A phone the person may take on a contract: the contract's total holds the tariff's months as well, so it is neither cheaper nor dearer than a shop's price; give both and say what each holds.
- An order from a web shop abroad: `import_cost` gives its cost delivered in BiH, an estimate; set it beside the BiH shops' price for the same product.
- A car bought abroad: `car_import_cost` gives its duty, VAT and homologation in BiH, an estimate, and whether its Euro standard may be registered; it holds no car's price, and registration, insurance and the road fee are not in it.
- Every price with where it was read: rehauz's offers with their shop, date read and link; a price from any other page with that page's link, kept apart from rehauz's offers. A price whose page is not at hand is not quoted. Where two sources give one shop different prices, give both with their dates.
- Prices come from a daily read: the price and stock are checked in the shop before paying.
- What the data does not hold: the delivery cost, the warranty (an official BiH distributor or not), paying in instalments with a BiH bank card, what is in the box. Name the ones that matter for this purchase, to check on the shop's page.
- Second-hand listings, used cars and real estate are not in rehauz's data; if the person asks for them, say so. A new car's list price at its BiH importer is in `price_list` (topic `cars`).
