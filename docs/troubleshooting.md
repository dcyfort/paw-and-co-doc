[← Documentation home](../README.md)

# Troubleshooting

---

## Setup

**A home page section shows placeholder images or example cards.**
That section needs a collection assigned. Click it in the theme editor and use the Collection setting. Placeholders exist so an unconfigured store still looks designed rather than broken. See [Home page](home-page.md).

**A footer column is missing.**
Footer link columns stay hidden until you assign a menu to them. Select the Footer section and assign one. See [Navigation](navigation.md).

**The footer contact column is missing.**
It appears once you fill in at least one of email, phone, or address in the Footer section. Blank fields are hidden so the footer never shows placeholder details.

**Footer legal links are missing.**
These come from **Settings → Policies** in Shopify admin. Only policies you have written appear. There is no theme setting for them.

**Social icons are missing from the footer.**
Each icon appears only once you add its URL in the Footer section.

---

## Products and collections

**No filters on collection pages.**
Install Shopify's free **Search & Discovery** app and configure filters there. If it is installed and filters still do not appear, your products likely lack variety — Shopify hides filters that would not narrow anything down. See [Collections and search](collections-and-search.md).

**A product shows "Choose Options" instead of "Quick Add".**
Expected. Products with variants link to the product page so the customer picks their own size or colour. Only single-variant products get a one-click add. See [Products](products.md).

**A badge is not showing.**
Check the tag spelling exactly: `exclusive`, `limited`, `best-seller`, `new`. Only one badge shows per product; if several apply, the highest priority wins.

**The Sale badge is not showing.**
The product needs a **Compare-at price** higher than its price. If it has one of the badge tags above, that badge takes priority instead.

**Product images look cropped.**
Product cards crop to a square from the centre. Keep the product centred in frame, or upload square images.

---

## Cart and checkout

**The cart drawer does not open.**
Usually a JavaScript conflict from another app. Check your browser's developer console for errors. The cart still works — the icon falls back to opening the cart page.

**Cart totals look wrong.**
The cart shows a subtotal before tax and shipping, which are calculated at checkout from the customer's address. The checkout total is the authoritative one.

**A discount code does not work in the cart.**
Codes are entered at checkout, which is standard Shopify behaviour.

---

## Content pages

**The contact form is not showing.**
Set the page's **Theme template** to `contact` in the page editor sidebar. See [Pages, blog and contact](pages-blog-contact.md).

**Contact form messages are not arriving.**
They go to the sender email under **Settings → Store details**. Check that address, including its spam folder.

**Blog posts are not showing.**
Confirm the posts are published rather than drafts, and that you are visiting the right URL. Shopify's default blog is at `/blogs/news`.

**The comment form is not showing.**
Comments are off by default. Enable them under **Online Store → Blog posts → Manage blogs**.

---

## Appearance

**Colors changed unexpectedly.**
Selecting a style preset replaces every color at once, overwriting manual changes. Pick your preset first, then fine-tune.

**Text is hard to read after changing colors.**
Check contrast between **Text** and **Background**, and between **Text on filled buttons** and **Primary, dark**. See [Theme settings](theme-settings.md).

**The layout looks wrong on my phone.**
Test on an actual device rather than a resized browser window. If a problem persists, note the device, browser, and page and include that when contacting support.

---

## Upload and installation

**"File must be a .zip less than 50 MB."**
Upload the theme archive itself, not a folder or a zip containing it.

**An upload error mentions `order`.**
A template file has been edited and its `order` array emptied. Re-upload an unmodified copy of the theme.

**I lost my settings after uploading a new version.**
Theme settings do not transfer between separate theme uploads. Configure the new version before publishing it, and keep the old one until you are happy. See [Installation](installation.md).

---

## Still stuck

When contacting support, include:

- Your store URL
- The page where the problem happens
- What you expected, and what happened instead
- Your device and browser
- A screenshot if the problem is visual
