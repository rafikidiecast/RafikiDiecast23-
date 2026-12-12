# RafikiDiecast23 starter website

This is a static website starter built with HTML, CSS and JavaScript. It does not use Shopify.

## Files
- `index.html` — page content and sections
- `style.css` — black / red / white design and mobile layout
- `script.js` — product price, cart and email order request

## Before publishing
1. Open `script.js`.
2. Set `productPrice` to your real price (example: `12.00`).
3. Replace `ADD-YOUR-EMAIL-HERE` with an email address you want customers to use.
4. In `index.html`, replace the product-photo placeholder with your own product photo. The simplest way:
   - Put your photo in this folder and name it `keychain.jpg`.
   - Find `<div class="product-image image-placeholder">` in `index.html`.
   - Replace that whole opening div and its contents with:
     `<div class="product-image"><img src="keychain.jpg" alt="Rafiki custom beaded keychain"></div>`
   - Add this to the end of `style.css`:
     `.product-image img{width:100%;height:100%;object-fit:cover}`
5. Replace the two sample background photos in `style.css` with your own photos when ready. They are currently external demo images.

## Free hosting with GitHub Pages
1. Create a free account at https://github.com/
2. Create a new public repository named `rafikidiecast23`.
3. Upload `index.html`, `style.css`, and `script.js` (and your photos).
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Select **main** and **/(root)**, then Save.
7. GitHub will show your public website URL after it publishes. It may take a few minutes.

## Important checkout note
The cart is a demo order-request cart. It opens an email with the customer's order details; it does not collect card payments or calculate shipping/tax. For real online checkout, connect a payment provider's hosted payment links or another supported checkout service. Do not collect or store card numbers in this static website.

A free GitHub Pages address is available; a custom domain such as `rafikidiecast23.com` usually costs money.
