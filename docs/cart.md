[← Documentation home](../README.md)

# Cart

The theme has two cart surfaces: a slide-out **drawer** available on every page, and a full **cart page** at `/cart`. Both stay in sync, because both are built from the same underlying markup.

---

## How it behaves

**Adding an item** opens the drawer with the item in it. No page reload, no navigating away from what the customer was browsing.

**Changing a quantity** updates the totals in place, in both the drawer and the cart page.

**Removing an item** updates immediately.

**Checkout** goes to Shopify's checkout, carrying any pending quantity changes with it.

There is nothing to configure. The cart has no theme settings, because its contents come entirely from your store.

---

## Rapid clicking

If a customer taps the plus button several times quickly, every tap counts. Requests are queued rather than dropped, so three fast taps result in a quantity of three, not one.

---

## Without JavaScript

Every cart action is a real form underneath. If a customer has JavaScript disabled or blocked:

- Add to Cart posts normally and takes them to the cart page.
- Quantity fields and an **Update Cart** button work as an ordinary form.
- Remove is a plain link.
- Checkout works.

The store remains fully usable. The only difference is that pages reload instead of updating in place.

---

## Taxes and shipping

Both the drawer and the cart page show a line reading *"Taxes and shipping calculated at checkout."* This reflects how Shopify works — final amounts depend on the customer's address, which is collected at checkout.

## Discounts

Discount codes are entered at checkout, which is Shopify's standard behaviour. The theme does not add a code field to the cart.

If an automatic discount applies to a line item, its name and amount appear under that item in the cart.

---

## International stores

If your store serves multiple countries or languages with URL prefixes such as `/en-ca/` or `/fr/`, the cart handles this correctly and keeps the customer's currency and language throughout.

---

## What the cart does not include

- **Free-shipping progress bar.** Not included.
- **Cart notes.** No order-notes field.
- **Upsells or recommended products in the cart.** Not included.

Each of these is available from Shopify apps if you want them.

---

Next: [Pages, blog and contact →](pages-blog-contact.md)
