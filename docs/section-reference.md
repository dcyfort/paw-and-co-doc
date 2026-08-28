# Section Reference

Every section in the theme, with all of its settings. Sections are edited in
**Online Store → Themes → Customize**, by selecting the section in the left sidebar.

Settings marked **—** have no default and start empty.

## Global sections

### Announcement bar

*Appears on:* Header group (every page)  
*File:* `sections/announcement-bar.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Show announcement bar | Checkbox | On | — |
| Message | Text | Free shipping on orders over $50 | — |
| Colors | Dropdown | Dark | Options: Dark, Primary, Accent. |

**Optional link**

| Setting | Type | Default | Notes |
|---|---|---|---|
| Link text | Text | Join the pack | — |
| Link URL | Link | — | The link only appears once both the text and the URL are set. |

### Header

*Appears on:* Header group (every page)  
*File:* `sections/header.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Logo image | Image | — | Leave blank to show your store name as text instead. |
| Logo width | Slider | 140 | Range 80–300px. |
| Menu | Menu picker | main-menu | Create menus under Online Store > Navigation. |
| Keep header visible when scrolling | Checkbox | On | — |

### Footer

*Appears on:* Footer group (every page)  
*File:* `sections/footer.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Brand tagline | Multi-line text | Premium, thoughtfully chosen essentials for dogs and cats… | — |

> Each icon appears only once you add its URL.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Instagram URL | Link | — | — |
| Facebook URL | Link | — | — |
| TikTok URL | Link | — | — |
| Pinterest URL | Link | — | — |

> The column is hidden until you assign a menu.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Column title | Text | Shop | — |
| Menu | Menu picker | — | — |

> The column is hidden until you assign a menu.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Column title | Text | Customer Care | — |
| Menu | Menu picker | — | — |

> Add your own details. Anything you leave blank is hidden, so the footer never shows placeholder contact information.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Column title | Text | Get In Touch | — |
| Email address | Text | — | — |
| Phone number | Text | — | — |
| Store address | Multi-line text | — | — |

### Cart drawer

*Appears on:* Every page (slide-out drawer)  
*File:* `sections/cart-drawer.liquid`

This section has no settings. Its content comes from your store data.


## Home page sections

### Hero

*Appears on:* Home page  
*File:* `sections/hero.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Eyebrow | Text | — | Small line of text above the heading. Leave blank to hide. |
| Heading | Text | Better Days Start With Happy Paws. | — |
| Description | Multi-line text | Premium food, toys, and gear chosen by pet parents who wa… | — |
| Trust line | Text | 12,000+ happy pet parents | Shown beside five stars, e.g. a customer count. |

**Buttons**

| Setting | Type | Default | Notes |
|---|---|---|---|
| Main button text | Text | Shop Dogs | — |
| Main button link | Link | — | Leave blank to link to all products. |
| Second button text | Text | Shop Cats | — |
| Second button link | Link | — | Leave blank to link to all products. |

**Image**

| Setting | Type | Default | Notes |
|---|---|---|---|
| Image | Image | — | Shown beside the text. Leave blank to show a full-width text-only hero. |
| Mobile image | Image | — | Optional. A portrait crop for phones. Leave blank to reuse the main image. |
| Image position (desktop) | Dropdown | Right | Options: Right, Left. |
| Show decorative shape behind image | Checkbox | On | — |

**Layout**

| Setting | Type | Default | Notes |
|---|---|---|---|
| Text alignment | Dropdown | Left | Options: Left, Center. |
| Background | Dropdown | Default | Options: Default, Contrast. |

> This section can be added to any page from **Add section** in the theme editor.

### Collection list

*Appears on:* Home page  
*File:* `sections/collection-list.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Heading | Text | Made for Good Dogs. | — |
| Description | Multi-line text | From sunrise walks to nap-time cuddles, everything your d… | — |
| Tiles per row (desktop) | Dropdown | 4 | Options: 2, 3, 4. |
| Button text | Text | Shop All Dogs | — |
| Button link | Link | — | Leave blank to link to all products. |
| Background | Dropdown | Default | Options: Default, Contrast (bordered). |

#### Block: Collection tile

Add, reorder, and remove these in the section's sidebar. Maximum 8.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Collection | Collection picker | — | Until you pick one, the tile shows a placeholder image and links to all products. |
| Title (optional) | Text | — | Leave blank to use the collection's own title. |
| Image (optional) | Image | — | Leave blank to use the collection's featured image. |

> This section can be added to any page from **Add section** in the theme editor.

### Featured collection

*Appears on:* Home page  
*File:* `sections/featured-collection.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Heading | Text | Pet Parent Favorites | — |
| Description | Multi-line text | The products pet parents keep coming back for, again and… | — |
| Collection | Collection picker | — | Until you pick one, this section shows placeholder cards. |
| Products to show | Slider | 6 | Range 2–12. |
| Layout | Dropdown | Carousel (swipe sideways) | Options: Carousel (swipe sideways), Grid. |
| Products per row (desktop, grid layout only) | Dropdown | 4 | Options: 2, 3, 4. |

**"View all" button**

| Setting | Type | Default | Notes |
|---|---|---|---|
| Show button | Checkbox | On | — |
| Button text | Text | View All | — |

> This section can be added to any page from **Add section** in the theme editor.

### Value props

*Appears on:* Home page  
*File:* `sections/value-props.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Eyebrow | Text | Why Pet Parents Love Us | — |
| Heading | Text | Built On Trust, Not Just Transactions. | — |
| Items per row (desktop) | Dropdown | 4 | Options: 2, 3, 4. |

#### Block: Value prop

Add, reorder, and remove these in the section's sidebar. Maximum 6.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Icon | Dropdown | Shield check | Options: Shield check, Heart, Paw, Truck. |
| Heading | Text | Premium Quality | — |
| Text | Multi-line text | Every product is made to last, tested for comfort, and bu… | — |

> This section can be added to any page from **Add section** in the theme editor.

### Testimonials

*Appears on:* Home page  
*File:* `sections/testimonials.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Eyebrow | Text | Customer Love | — |
| Heading | Text | What Pet Parents Are Saying | — |

#### Block: Review

Add, reorder, and remove these in the section's sidebar. Maximum 8.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Quote | Multi-line text | This is the best purchase we've made for our pet. | — |
| Customer name | Text | Sarah M. | — |
| Pet name (optional) | Text | Biscuit | — |
| Rating | Slider | 5 | Range 1–5. |
| Photo (optional) | Image | — | — |

> This section can be added to any page from **Add section** in the theme editor.

### Social gallery

*Appears on:* Home page  
*File:* `sections/social-gallery.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Handle text | Text | @pawandco.shop | — |
| Heading | Text | Follow the Fun. | — |
| Button text | Text | Follow Us on Instagram | — |
| Button link | Link | — | Your social profile URL. The button is hidden until you set this. |

#### Block: Image

Add, reorder, and remove these in the section's sidebar. Maximum 8.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Image | Image | — | Shows a placeholder until you upload one. |
| Link (optional) | Link | — | Link to the post. Without one the tile is shown but is not clickable. |

> This section can be added to any page from **Add section** in the theme editor.

### Newsletter

*Appears on:* Home page  
*File:* `sections/newsletter.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Heading | Text | Good Things for Good Pets. | — |
| Description | Multi-line text | Get new arrivals, exclusive offers, and pet-approved favo… | — |
| Email field placeholder | Text | you@email.com | — |
| Button text | Text | Join the Pack | — |
| Small print below the form | Text | No spam. Just the good stuff. | — |
| Message shown after signing up | Text | Thanks for joining the pack! | — |

> Subscribers are saved to Customers in your Shopify admin with the tag "newsletter".


> This section can be added to any page from **Add section** in the theme editor.


## Store templates

### Main product

*Appears on:* Product pages  
*File:* `sections/main-product.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Show product vendor above the title | Checkbox | Off | — |
| Show sticky Add to Cart bar on mobile | Checkbox | On | — |

#### Block: Collapsible row

Add, reorder, and remove these in the section's sidebar. Maximum 8.

| Setting | Type | Default | Notes |
|---|---|---|---|
| Heading | Text | Shipping & Returns | — |
| Content | Rich text | <p>Free shipping on orders over $50. Returns accepted wit… | — |

### Main collection

*Appears on:* Collection pages  
*File:* `sections/main-collection.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Products per page | Slider | 16 | Range 8–48. |
| Products per row (desktop) | Dropdown | 4 | Options: 2, 3, 4. |

### Collections list

*Appears on:* Collections list page  
*File:* `sections/main-list-collections.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Eyebrow | Text | — | Small line of text above the heading. Leave blank to hide. |
| Heading | Text | Shop by Collection | — |
| Description | Multi-line text | — | — |
| Include empty collections | Checkbox | Off | Off by default, so collections with no products stay hidden. |
| Show product count on each tile | Checkbox | On | — |
| Collections per row (desktop) | Dropdown | 4 | Options: 2, 3, 4. |

### Main cart

*Appears on:* Cart page  
*File:* `sections/main-cart.liquid`

This section has no settings. Its content comes from your store data.

### Main search

*Appears on:* Search results page  
*File:* `sections/main-search.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Products per page | Slider | 16 | Range 8–48. |


## Content templates

### Blog posts

*Appears on:* Blog page  
*File:* `sections/main-blog.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Eyebrow | Text | From the Journal | Small line of text above the blog title. Leave blank to hide. |
| Description | Multi-line text | — | Shown under the blog title. |
| Show topic filter | Checkbox | On | Lets readers filter posts by the tags you add in Shopify admin. |
| Posts per page | Slider | 9 | Range 3–24. |
| Posts per row (desktop) | Dropdown | 3 | Options: 2, 3, 4. |

### Blog post

*Appears on:* Blog post pages  
*File:* `sections/main-article.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Show link back to the blog | Checkbox | On | — |
| Show featured image | Checkbox | On | — |
| Show author name | Checkbox | On | — |
| Show post tags | Checkbox | On | — |

> Comments are turned on per blog under Online Store > Blog posts > Manage blogs.


### Main page

*Appears on:* Standard pages  
*File:* `sections/main-page.liquid`

This section has no settings. Its content comes from your store data.

### Contact form

*Appears on:* Contact page template  
*File:* `sections/contact-form.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Heading | Text | Send Us a Message | — |
| Description | Multi-line text | Questions about an order, a product, or your pet's perfec… | — |
| Show phone number field | Checkbox | Off | — |
| Button text | Text | Send message | — |
| Message shown after sending | Text | Thanks for getting in touch. We will reply as soon as we… | — |

> Messages are delivered to the sender email set in Shopify admin under Settings > Store details.


> This section can be added to any page from **Add section** in the theme editor.

### Password page

*Appears on:* Password page  
*File:* `sections/main-password.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Logo | Image | — | Leave blank to show your store name as text. |
| Logo width | Slider | 180 | Range 80–300px. |
| Heading | Text | Something Good Is Coming. | — |
| Description | Multi-line text | We're putting the finishing touches on the shop. Leave yo… | Only shown if you have not set a password page message in Online Store > Preferences. |

**Email signup**

| Setting | Type | Default | Notes |
|---|---|---|---|
| Show email signup | Checkbox | On | — |
| Signup heading | Text | Be first through the door | — |
| Email field placeholder | Text | you@email.com | — |
| Button text | Text | Notify me | — |

### Main 404

*Appears on:* 404 page  
*File:* `sections/main-404.liquid`

| Setting | Type | Default | Notes |
|---|---|---|---|
| Heading | Text | Page not found | — |
| Description | Multi-line text | The page you're looking for doesn't exist or has been moved. | — |
