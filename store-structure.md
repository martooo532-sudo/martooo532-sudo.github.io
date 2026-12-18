# Markatooo store structure

How the store site is put together, so every store follows the same pattern.
Part one of the owner's spec (18 Dec 2026). Everything below is built on the live
site and reads the same product feed.

## The pages

| Page | URL | What it shows |
| --- | --- | --- |
| Company page | `/` (index.html) | Four rows, one per store, in the owner's order: Temu, Amazon, Walmart, Martooo |
| Store page | `/temu.html`, `/walmart.html`, `/amazon.html`, `/martooo.html` | That store's categories, one product standing for each |
| Category page | `/category.html?store=Temu&cat=Toys` | Only that category's products, for that one store. `cat=all` lists the whole store |
| Product page | `/product.html?store=Temu&id=<product id>` | The product, plus similar products from the same store |

The four store pages, the category page and the product page are the same file with a
different `window.PAGE_MODE` / `window.STORE_PAGE` at the top of the body. Everything else
(product cards, prices, reviews, the merchant form, the ad slots, the footer) is shared.

## The rules

1. **One row per store on the company page.** No row ever shows a store's whole catalogue.
2. **One product per category in a row.** The card is the category's most important
   product, and it carries a chip with the category name so a shopper knows what tapping
   it opens.
3. **Rows alternate direction.** The first strip with products walks right, the next left,
   the next right, the next left. A row only moves when it has something in it.
4. **A card in a row opens that category, in that store.** Never a mixed list, never
   another store's products.
5. **A store page shows its categories.** Each category card carries the category name,
   how many products it holds, and the one product that stands for it. Tapping it opens
   the category page.
6. **A category page shows one category of one store.** Tapping a product there opens the
   product page.
7. **A product page shows similar products from the same store**, same category first,
   then the rest of that store. The link out to the store that sells it stays on the card.
8. **An empty store still works.** It keeps its row on the company page with its
   coming-soon line, and its own page shows "No <store> products yet" instead of breaking.

## Which product stands for a category

`heroProduct()` picks one product per category, in this order:

1. a product with a badge (sale, new, and so on)
2. a product with a picture
3. the highest priced product in the category (the flagship)
4. the longest title, then the lowest id, so the pick never jumps around between loads

Changing that order changes what the whole site puts forward, so it lives in one place.

## How the pages are built

- The feed is `https://markatooo-api.martooo532.workers.dev?action=products`, the same
  products the owner panel writes.
- `index.html` is the master file. The other pages are copies with the two lines at the
  top of `<body>` changed (`window.PAGE_MODE`, `window.STORE_PAGE`) and their own title.
- Cards carry `data-href`; one click handler at the bottom of the script follows it. That
  is why the drifting rows (which clone their cards) keep working links.

## Adding a new store

1. Add the store name to `STORE_SECTION_ORDER` (and `STORE_CHIP_ORDER`,
   `ALWAYS_SHOWN_STORES`, `STORE_SOON_TEXT` if it can be empty).
2. Add it to `STORE_FILE_BY_NAME` so its links resolve.
3. Copy `temu.html` to `<store>.html`, change `window.STORE_PAGE` and the `<title>`.
4. Nothing else: categories, category pages, product pages and the empty state all follow
   from the products the panel holds for that store.

## Not in this part

Part two of the owner's request is still open: it is not built here.
