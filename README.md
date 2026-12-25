# rehauz

rehauz gives Claude the prices of new products in several hundred web shops in Bosnia and Herzegovina, read every day, other prices people look up there (fuel, published price lists, phones on operators' contracts, the cost of an order from abroad or of importing a car), and a short guide for shopping there. Ask in your own words, for example "najjeftiniji TV 55 do 750 KM" or "je li ovo sniženje stvarno", and Claude answers with the shop, the price in KM, the stock, the date the price was read and a link to the product's page in the shop.

## What is inside

- **The rehauz MCP server**, `https://api.rehauz.com/mcp` (the same server as the rehauz connector in Claude's directory). Nine read-only tools, and three for your account's wish list:
  - `search_products`: search by name, model or type, within a price range, in stock only and cheapest first if you wish;
  - `find_same_product`: the same product in other shops, from a shop's product link or a barcode;
  - `price_history`: how one offer's price changed, from rehauz's daily reads since 19 November 2026;
  - `list_shops`: the shops rehauz reads;
  - `fuel_prices`: what fuel costs in BiH, the price each large chain charges most often (the BiH auto club's weekly table) and the cantons with the highest and lowest average (the FBiH ministry's monthly bulletin);
  - `price_list`: prices from published price lists in BiH, with the date each list gives them: ski passes, ready-mix concrete and building materials, household electricity, water, sewage and waste, the FBiH road fee, public transport, motorway tolls, parking, taxis, public kindergartens, new cars' list prices at their importers;
  - `phone_contract`: mobile operators' offers of a phone on a 12 or 24 month contract, beside the phone's lowest price in BiH web shops;
  - `import_cost`: what an order from a web shop abroad costs delivered in BiH, with customs duty and VAT (an estimate by the customs authority's rules);
  - `car_import_cost`: what a car bought abroad costs once through customs and homologated in BiH: duty, VAT, homologation and the Euro standard check (an estimate, each rule with its official source);
  - `add_to_wish_list`, `wish_list`, `remove_from_wish_list`: on your word, put a product Claude found on your rehauz wish list (every shop or one; under a price, any drop, back in stock), see what is on it, take it off. rehauz tells you by email, in the Android app and on rehauz.com; the list is the same as on rehauz.com/cijene. They change only your own list.
- **The skill `kupovina-bih`**: how to search the way BiH shops title products, how to tell two models or a kit from a bare tool apart, how to check whether a discount is real, and what to tell the buyer to check in the shop (delivery, warranty, instalments, what is in the box).

## Sign-in and limits

The server answers only through a rehauz account. When Claude first connects, it opens rehauz's sign-in (with a Google account) and asks you to allow access. Your connections, personal keys and the day's use are on `https://rehauz.com/racun`, where you can also revoke a connection or delete the account.

An account has 150 searches a day: `search_products`, `find_same_product` and `phone_contract` count against them. `price_history` has 100 a day of its own, `add_to_wish_list` adds at most 50 products a day, and `list_shops`, `fuel_prices`, `price_list`, `import_cost`, `car_import_cost`, `wish_list` and `remove_from_wish_list` have no daily limit.

## What the plugin sends and keeps

The plugin runs nothing on your computer and has no hooks or scripts. It connects Claude to rehauz's server, which receives only what a tool asks for (search words, a product link or barcode, an offer number, part of a shop's name; for fuel, price lists, phone contracts, orders from abroad and importing a car, the kind of fuel, a place or fuel chain, a price list's kind, item, whom the price is for and day, a phone's model and contract length, a price, delivery, currency and kind of goods, or a car's price, costs to the border, fuel, whether it is new, Euro standard, engine size, proof of EU origin and COC; for the wish list, an offer number, every shop or one and what you want to hear about, or a kept product's id), never the rest of your conversation. A product put on your wish list is kept with your account, as one you keep yourself; `wish_list` sends Claude your favourites and wish list with today's prices, the last 30 days' alerts, whether email alerts are on and how many devices get them. rehauz counts calls per account and day and does not store the search words with your account: those of a product search that found nothing or only near models are kept, without the account, for up to 90 days. Details: `https://rehauz.com/privatnost`.

rehauz sells nothing and shows no ads: you buy in the shop. Shop prices are from a daily read, so check the price and stock in the shop before you pay; a fuel price or a price list's price carries its source's date.

Contact: kontakt@rehauz.com.
