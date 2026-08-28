[← Documentation home](../README.md)

# Products

---

## Product badges

Badges are driven entirely by **product tags**. No app and no metafields are needed. Add a tag to a product in Shopify admin and the badge appears everywhere that product is shown.

| Tag | Badge |
|---|---|
| `exclusive` | Exclusive |
| `limited` | Limited |
| `best-seller` | Best Seller |
| `new` | New |

Tags must be spelled exactly as shown, including the hyphen in `best-seller`. Tags are not case-sensitive.

### The Sale badge

If a product has none of those tags but has a **Compare-at price** higher than its price, it automatically shows a **Sale** badge, and the original price appears struck through beside the current one.

### Only one badge shows

Where several could apply, this order decides: **Exclusive → Limited → Best Seller → New → Sale**. A product tagged both `new` and `best-seller` shows Best Seller.

---

## The product page

**Image gallery.** All product images appear as thumbnails. Click one to swap the main image. If a variant has its own image, selecting that variant switches the gallery to it automatically.

**Variant picker.** Options appear as pills. Combinations that do not exist are handled: selecting an unavailable combination disables the Add to Cart button and labels it *Unavailable*. The page URL updates as you choose, so a customer can bookmark or share a specific variant.

**Quantity stepper.** Plus and minus buttons alongside a typed field.

**Collapsible rows.** Add up to eight expandable sections for shipping, care instructions, materials, sizing, and so on. These are blocks on the Main product section — add, reorder, and edit them in the theme editor. Content accepts rich text, so you can use lists and links.

**Sticky Add to Cart bar.** On phones, once the main Add to Cart button scrolls out of view, a compact bar slides up from the bottom with the product name, price, and a second Add to Cart button. This can be turned off.

**Vendor.** Optionally show the product vendor above the title.

**Search engine data.** Every product page includes structured data, so Google can show price and availability directly in search results. This is automatic.

---

## Quick Add, and why some products say "Choose Options"

On product grids, single-variant products get a **Quick Add** button that adds straight to the cart.

Products **with** variants show **Choose Options** instead, linking to the product page.

This is deliberate. A one-click add on a product with sizes would silently pick a variant for the customer — usually whichever happens to be listed first. That leads to wrong-size orders and returns. Sending the customer to the product page to choose takes one extra click and prevents that.

---

## Prices

Products whose variants differ in price show **"From $X"** using the lowest price.

Sale prices show the original struck through beside the current price. Screen readers hear these labelled as "Regular price" and "Sale price" rather than two bare numbers.

---

## Sold-out products

Sold-out products show a disabled **Sold Out** button in place of Quick Add, and the Add to Cart button on the product page is disabled and relabelled.

The theme does not include a back-in-stock notification form. Several free Shopify apps add one if you need it.

---

## Product images

Upload the largest images you have — at least 1200 × 1200 px. Shopify generates smaller versions automatically, and the theme requests the right size for each device, so large originals do not slow the store down.

Product cards crop to a square. Images that are not square are cropped from the centre, so keep the product centred in frame.

---

Next: [Collections and search →](collections-and-search.md)
