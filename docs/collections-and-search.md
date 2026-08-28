[← Documentation home](../README.md)

# Collections and Search

---

## Collection pages

Every collection you create in Shopify admin gets a page automatically. The theme adds:

- A banner using the collection's image and description, if set.
- A product count.
- Filtering and sorting.
- A configurable product grid (2, 3, or 4 per row on desktop; always 2 on phones).
- Pagination, with products per page adjustable from 8 to 48.

Adjust these on the **Main collection** section in the theme editor.

### The banner

The banner uses the collection's own image and description from Shopify admin, not a theme setting. If a collection has no image, the title and description show on the page background instead.

Set these under **Products → Collections →** your collection.

---

## Filtering

Filtering is **native to Shopify**. There is nothing to switch on in the theme.

### Setting it up

1. Install **Search & Discovery** from the Shopify App Store if it is not already installed. It is free and made by Shopify.
2. Go to **Apps → Search & Discovery → Filters**.
3. Add the filters you want: availability, price, product type, vendor, or any tag.

Filters appear on your collection pages immediately.

### Why no filters are showing

Shopify hides a filter when it would not narrow anything down. If all your products share one price and have no distinguishing tags, there is nothing to filter by. This is usually what is happening on a new store with a handful of test products.

Add more varied products, or more tags, and the filters appear.

### How filtering behaves

- On desktop, filters sit in a sidebar beside the products.
- On phones, a **Filter & Sort** button opens them in a slide-out panel.
- Active filters show as removable chips above the products, with a **Clear all** link.
- Changing a filter applies it immediately.
- With JavaScript disabled, the same controls work as an ordinary form with an **Apply Filters** button.

### Price filters

Price range filters show two number fields, in your store's currency. These accept whole currency units — enter `25`, not `2500`.

---

## Sorting

The sort dropdown offers Shopify's standard options: Featured, Best selling, Alphabetical, Price, and Date. Which appear depends on the collection.

To change the default order, edit the collection in Shopify admin and set its sort order there.

---

## Empty collections

A collection with no products shows a short message and a link to all products.

If products are hidden by active filters, the message says so instead and offers a **Clear all filters** link, so a customer never hits an apparent dead end.

---

## The collections list page

Your store has a page at `/collections` listing every collection. By default it hides collections with no products in them; there is a setting to include them.

Add a link to this page from your main menu if you want customers to browse collections directly.

---

## Search

The search page covers **products**. It is reachable from the search icon in the header on desktop, and from the menu panel on phones.

Results use the same product cards as everywhere else, with pagination. Searches that return nothing show a message and a link to browse all products.

### Improving search results

Search quality is controlled by Shopify, not the theme. To improve it, use **Apps → Search & Discovery → Search**, where you can add synonyms so that, for example, a search for "lead" also finds products named "leash".

---

Next: [Cart →](cart.md)
