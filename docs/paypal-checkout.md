# Shop ↔ payment store

The site is static; PayPal secrets live only in `band_payment_store`.

This site talks to the **shop-grade** payment store API (simplify lineage):

- Merch: `POST /orders` with `{ customer_email, items: [{ product_id, variant_id, quantity }] }`
- Response: `payment_approval_url` (redirect the buyer there)
- No `project` slug, no `/api/*` prefix, no address body on create

## Production

- Website builds default to `PUBLIC_PAYMENT_API_URL=https://band-payment-store.thunor97.net`
- Staging deploys from `main` set `PUBLIC_PAYMENT_API_URL=https://band-payment-store-staging.lucasspiteri.workers.dev`
- That host must run a store build that exposes `POST /orders` and allows this site’s origin in `CORS_ALLOWED_ORIGINS`

## Local + PayPal sandbox (or simulator)

1. Start payment store on **8083** (matches `test_store_front`):
   - `cargo run --bin band_payment_store -- --env-test`
   - Optional: `cargo run --bin paypal_simulator` and point `PAYPAL_BASE_URL` at it with `ALLOW_PAYPAL_SIMULATOR=1`
2. In this repo: `PUBLIC_PAYMENT_API_URL=http://127.0.0.1:8083`
3. `npm run dev` → merch checkout when an item has `productId` + `variantId` and `status: available`

Donations / address-suggest are **not** on this store API yet — shop support copy points at Bandcamp for now.

After PayPal approval, the **payment store** handles return/capture (`/return`, `/orders/pay`). No capture call from this Astro site.
