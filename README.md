# Expedibox × Shopify — Merchant Proposal Site

Password-protected single-page proposal for Yann Daigneault (Expedibox), recapping our B2B discovery call: pricing and terms, the recommended self-serve setup, case studies, and live store examples.

**Access code:** shared separately with the merchant.

## How it works

Content is AES-GCM encrypted with a key derived from the password via PBKDF2 (250k iterations). Decryption happens client-side in the browser. Without the password, the page shows only the gate.

## Rebuild after editing content

```
node build.js <password>
```

Source files in `src/` are gitignored. Built artifact lives in `docs/` and is served by GitHub Pages.
