# ShopLink

**ShopLink** is a simple online shop platform that sends customer orders straight to the shop owner's **WhatsApp**. Customers browse products, add them to a cart, enter their name and location, and tap one button to send a ready-written order message.

This repository holds the ShopLink store for **Samax Enterprises**. The whole shop is a single `index.html` file. There is no build step, no database and no server to run.

> Built by **Orono Sam**

---

## Features

- **Product catalogue** with search and category filters
- **Product pages** with photos, price, description, key features, specifications and a "Before ordering" note
- **Photo sliders** for products with several pictures (auto-slide, swipe, arrows and dots)
- **Cart and checkout** with quantities, a running total and customer name, location and note
- **WhatsApp ordering**: one tap opens WhatsApp with the full order written out
- **Call now** button on each product page
- **Fully responsive** from small phones to large desktop screens
- **Light and dark themes** that follow the device, with a toggle in the header
- **Opening splash screen** with the ShopLink shopping bag icon
- **Works offline-friendly**: everything, including the photos, lives inside one file
- All prices are shown in **Uganda Shillings (UGX)**

---

## Repository contents

| File | What it is |
|------|------------|
| `index.html` | The complete store: layout, styles, code, products and photos |
| `README.md` | This guide |

---

## Run it locally

1. Download or clone the repository.
2. Open `index.html` in any modern browser (Chrome, Safari, Edge or Firefox).

That's all. No installation is needed.

---

## Deploy it

Because the shop is one static file, it can be hosted anywhere that serves static pages.

### Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and import this repository.
2. Set the project name (for example `shoplink`).
3. Leave **Framework Preset** as **Other** and do not add a build command.
4. Click **Deploy**.

To make the site public, open the project's **Settings → Deployment Protection** and turn off **Vercel Authentication** if it is on.

Every time you commit a new `index.html`, Vercel redeploys automatically.

### Netlify

Drag a folder containing `index.html` onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect this repository from the Netlify dashboard. Sign in so the site is kept.

### GitHub Pages

In the repository, open **Settings → Pages**, choose the `main` branch and the root folder, then save.

---

## Customise the shop

All settings are near the top of the `<script>` section in `index.html`.

### Shop details

```js
const STORE = {
  name: "Samax Enterprises",
  tagline: "Pick what you need and send your order on WhatsApp. We reply to confirm.",
  phone: "256749114303",   // WhatsApp number, digits only, with country code, no + sign
  cur: "UGX"
};
```

The `phone` value is the number that receives every order and is also used by the **Call now** button, unless a product has its own phone number.

### Add a product

Add an object to the `PRODUCTS` array:

```js
{
  id: 120,                       // a unique number
  name: "Product name",
  price: 25000,                  // number only, in UGX
  cat: "Category name",          // creates a filter tab automatically
  img: IMG_EXAMPLE,              // the main photo
  item: "Short type",            // shown in the "Item" box on the product page
  desc: "A short description.",
  feat: ["Feature one", "Feature two"],
  specs: [["Colour", "Black"], ["Material", "Cotton"]],
  note: "Confirm sizes and colours before ordering."
}
```

### Optional product fields

| Field | Purpose |
|-------|---------|
| `imgs` | A list of photos. When there is more than one, the product page shows a slider |
| `blur` | `true` fills the space around each slider photo with a soft blurred background |
| `ar` | Photo shape on the product page, for example `"1/1"` or `"4/5"` |
| `fit`, `bg` | Show the whole photo (`"contain"`) on a chosen background colour |
| `pos` | Which part of the photo to focus on in the grid, for example `"50% 12%"` |
| `unit` | A small label beside the price, for example `"each"` |
| `seller`, `type` | Seller name and line under it, for products sold by someone else |
| `phone`, `tel` | The seller's phone number for display (`phone`) and for dialling (`tel`, digits only) |
| `badge` | A label on the photo, for example `"Sponsored"` |

### Add photos

Photos are stored inside `index.html` as compressed JPEG data, so the shop needs no separate image files. To add one:

1. Resize the photo so its longest side is about 700 pixels and save it as a JPEG at around 60–70% quality.
2. Convert it to a base64 data link and save it as a constant, for example `const IMG_EXAMPLE = "data:image/jpeg;base64,...";`.
3. Use that constant in the product's `img` (and `imgs`) field.

If you prefer, you can also keep photos in an `images/` folder in this repository and point `img` at a file such as `"images/product.jpg"`. This works when the site is hosted, and keeps `index.html` smaller.

---

## How ordering works

1. The customer adds items to the cart and taps the cart icon.
2. They enter their **name** and **delivery location** (and an optional note).
3. They tap **Send order on WhatsApp**.
4. WhatsApp opens with a message like this, addressed to the shop's number:

```
Hello Samax Enterprises, I would like to order:

• 1 x Product name = UGX 25,000

Total: UGX 25,000
Name: Customer name
Location: Customer location

Sent via ShopLink
```

Payment and delivery are then agreed in the WhatsApp chat. ShopLink does not process payments.

---

## Good to know

- **Prices and details** shown in the shop are the shop owner's to confirm. Check them before you publish.
- **Stock and delivery fees** are not tracked by the page. Confirm them with the customer on WhatsApp.
- The cart is remembered in the customer's own browser only. Nothing is stored on a server.
- To change products, edit `index.html` and commit the change. The live site updates after the next deploy.

---

## Contact

For custom systems, shop builds and consultations, contact **Orono Sam** on **+256 749 114303**.

---

© Samax Enterprises. Built with ShopLink by Orono Sam. All rights reserved.
