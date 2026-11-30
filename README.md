# Cape Town Guide: sales page

Static sales page for **Cape Town in 7 Days** (Roam Mzansi). It's a single `index.html` with images in `assets/`, and needs no build step.

- Checkout: the pricing-card button links to Escalepay.
- Meta Pixel: `PageView`, `ViewContent` and `InitiateCheckout` events (Purchase fires on the gateway).
- Deploy: Vercel, static (`vercel.json` sets cache headers).
