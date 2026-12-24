
# NYM STORE
**POWERED BY NYM TECH**

Premium minimal multi-category e-commerce demonstration.

## Features
- Responsive storefront and multi-page navigation
- Product catalogue across Fashion, Shoes, Gadgets, Electronics, Beauty and Accessories
- Product detail pages with size, colour, quantity selection and optional multi-image gallery
- Admin product editor accepts additional distinct gallery image URLs (comma separated)
- Search, category filter and sorting
- Wishlist and shopping cart using browser LocalStorage
- Demo checkout and order confirmation
- Admin dashboard: product add/edit/delete, order status updates, overview and settings
- GitHub Pages compatible static frontend

## Run locally
Open `index.html` in a browser, or serve this folder with a local static web server.

## Admin demo access
- Open `/admin/`
- Demo password: `nymdemo123`

**Important:** This is a frontend portfolio demo. Admin login is a client-side demonstration gate, not production authentication. Data is stored in the current browser's LocalStorage and SessionStorage. It is not shared between customers, browsers or devices. Do not use for real customer information or payments.

## Before production
Connect Firebase (or another backend), implement server-enforced authentication and role-based authorization, secure database rules, image storage, order validation, backups, privacy/terms pages and a real payment provider. Never rely on frontend-only access checks for admin security.

## Branding
Footer and brand identity: **POWERED BY NYM TECH**


## Demo inventory
The storefront includes 52 sample products across Fashion (10), Shoes (10), Gadgets (8), Electronics (8), Beauty (8), and Accessories (8). Existing browser demo data is migrated once to add the new sample items while retaining existing product edits.


## Latest storefront refinements
- 52 sample products across six categories (seeded by the storefront script).
- Photo-based category tiles, header search, featured and popular product sections.
- Sample review cards, trust-information strip and visual payment-brand row.
- Reviews, payment methods and trust statements are explicitly labelled as demo/sample content; no real payment gateway or verified customer reviews are connected.
- Header search submits to the Shop page and filters product names and category names.

After uploading the updated files, refresh the site. If an older cached version remains, clear the browser site data or wait for the service-worker cache to update.

## Final storefront fixes
- Free shipping for subtotals of ৳5,000 or more; ৳80 otherwise, consistently applied in cart, checkout and saved demo orders.
- Wishlist heart and detail-page button update immediately without a reload.
- Subscribe form shows ‘Thanks for subscribing!’ (demo only; no mailing list is connected).
- Product gallery supports multiple distinct image URLs through an optional `gallery` array; products without extra image URLs display a single image cleanly.
- Service-worker cache version updated so deployed browsers can receive the latest assets.
