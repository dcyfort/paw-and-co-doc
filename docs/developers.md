[← Documentation home](../README.md)

# Developer Reference

For anyone editing the theme code directly. Everything in the other pages is achievable through the theme editor; this page is for going further.

---

## File structure

```
assets/
  base.css                  All styling. No preprocessor, no build step.
  main.js                   All behaviour. Vanilla JavaScript, no dependencies.
config/
  settings_schema.json      Theme settings definitions
  settings_data.json        Current values and the six presets
layout/
  theme.liquid              Main layout
  password.liquid           Password page layout
locales/
  en.default.json           Locale file
sections/                   22 sections
snippets/                   26 reusable partials
templates/                  13 templates
```

There is no build step. Edit a file, upload it, done.

---

## Styling

All colors and fonts are CSS custom properties, written into the page by `layout/theme.liquid` from theme settings:

```css
--color-bg  --color-surface  --color-primary  --color-primary-dark
--color-secondary  --color-accent  --color-text  --color-muted
--color-on-primary  --color-border
--font-display  --font-body
```

`base.css` only ever reads these through `var()`. **Never hard-code a color value** — doing so breaks the preset system, because that element stops responding when a merchant switches presets.

Structural values (spacing, radii, shadows, container width, easing) are also custom properties, defined at the top of `base.css`. These are intentionally not merchant-editable.

### Layout classes worth knowing

| Class | Purpose |
|---|---|
| `.container` | Max-width wrapper with responsive padding |
| `.product-grid` | The one grid used by product, collection, search, blog, and value-prop layouts. Column count from `--grid-columns`, set inline per section |
| `.media-frame` | Image container with aspect ratio, rounded corners, and hover zoom |
| `.rte` | Rich text from Shopify admin — restores list markers and link underlines that the global reset removes |
| `.btn` / `.btn--primary` / `.btn--outline` / `.btn--sm` | Buttons |
| `.sr-only` | Visually hidden, still read by screen readers |

---

## Images

**Always render images through `snippets/responsive-image.liquid`.** It builds the `srcset`, applies a per-call-site `sizes`, and sets `width`/`height` that match the crop.

```liquid
{%- assign card_alt = product.featured_image.alt | default: product.title -%}
{%- render 'responsive-image',
  image: product.featured_image,
  alt: card_alt,
  ratio: '1/1',
  sizes: '(min-width: 900px) 25vw, 45vw',
  placeholder: 'product-1'
-%}
```

| Parameter | Purpose |
|---|---|
| `image` | Shopify image object. When blank, renders `placeholder` instead |
| `alt` | Alt text. Pass `''` for decorative images |
| `ratio` | `'w/h'` to hard-crop. Omit to keep the source proportions |
| `sizes` | The `sizes` attribute. Always pass a real value |
| `loading` | `'lazy'` (default) or `'eager'` |
| `fetchpriority` | `'high'` on the LCP image only |
| `placeholder` | Shopify placeholder name shown when no image is set |

Hand-writing an `<img>` tag reintroduces layout shift, because the width and height attributes have to agree with the crop.

Note that Liquid does not allow filters on `render` arguments. Assign first, then pass the variable, as above.

---

## JavaScript

`assets/main.js` has no dependencies and no build step. Two conventions matter:

**Everything is idempotent.** `shopify:section:load` fires for every section whenever a merchant edits one in the theme editor. Init functions mark what they have wired with a `data-*Bound` attribute and return early on a second pass, so listeners never stack up.

**Nothing is required.** Add to cart, quantity changes, removal, filtering, and sorting are all real form submissions in the markup. JavaScript intercepts them to avoid page reloads. With scripting disabled, the store still works.

### Drawers

The mobile nav, filter panel, and cart drawer share one `createDrawer()` factory, which provides the backdrop, Escape handling, focus trapping, and focus restoration. Use it rather than writing another drawer.

### Cart

Cart markup lives in Liquid, never in JavaScript. After a mutation, the theme asks Shopify's Section Rendering API to re-render the cart sections in the same response and swaps the HTML in. There is one source of truth for how a cart line looks.

Cart endpoints come from `window.theme.routes`, populated from Shopify's `routes` object, so the theme stays correct on locale- and market-prefixed storefronts.

### Strings

User-facing strings come from Liquid — either `window.theme.strings` or `data-label-*` attributes — rather than being written in JavaScript, so they stay editable.

---

## Adding a section

1. Create `sections/my-section.liquid`.
2. Add a `{% schema %}` block with a `name` and `settings`.
3. Include `"presets": [{ "name": "My section" }]` to make it addable from the theme editor.
4. Add `{{ block.shopify_attributes }}` to block elements so theme-editor selection works.

---

## Before shipping a change

Run Shopify's linter from the theme directory:

```
shopify theme check
```

The theme ships with zero offenses. Keep it that way.

To build a distributable zip:

```
shopify theme package
```

This includes only folders matching Shopify's theme structure, so documentation and repository files are excluded automatically.

---

## Deliberate omissions

These are not bugs. Each was left out to keep the theme fast and dependency-free:

- No blog sidebar or related-posts module
- No free-shipping progress bar or cart notes
- No back-in-stock notifications
- No product quick-view modal
- No mega-menu (Shopify menus support one level of nesting)
- No customer account templates — current Shopify stores use Shopify-hosted customer accounts, which need no theme templates

---

## Translations

The theme ships with English strings written directly into the Liquid files rather than a full locale file. Translating it means editing those strings in the section files. If you need multi-language support, plan for that work.
