# My Mutt Life content repository

## Purpose

This repository is the Astro content archive and migration toolkit for My Mutt Life. It is **not** the production storefront. The customer-facing store and canonical domain are Shopify at `https://mymuttlife.co.uk`.

The Cloudflare Pages deployment at `https://mymuttlife.pages.dev` is a non-indexable reference build. Do not connect `mymuttlife.co.uk` to this project and do not publish overlapping pages as indexable content.

## Safe workflow

- Use Node 22 or newer.
- Install with `npm ci` and verify with `npm run build`.
- Treat `src/content/blog` as source material. Before publishing an article to Shopify, check whether the handle already exists and preserve the live URL.
- Keep staging pages `noindex, nofollow` unless the business deliberately assigns them a unique public purpose and a separate SEO plan.
- Never add Shopify Admin API tokens, Google credentials, customer data, order data, or `.env` files to Git.
- Do not run upload or migration scripts against Shopify without an explicit content review, a dry run, and confirmation immediately before the write.
- Prefer Shopify CSV exports/imports or an approved Shopify app workflow over one-off long-lived Admin API tokens.

## Source-of-truth boundaries

- Products, collections, orders, policies, navigation, and live blog content: Shopify.
- Storefront presentation: `robbie1209/mymuttlife-shopify-theme` after it has been synchronized with the current unpublished Shopify theme.
- Long-form draft/reference content and migration utilities: this repository.
- Analytics and advertising configuration: the relevant Google account; document identifiers and status, never secrets.

## SEO rules

- Only Shopify pages may claim canonical URLs on `mymuttlife.co.uk`.
- Do not create a second sitemap for the retail domain. Shopify owns `https://mymuttlife.co.uk/sitemap.xml`.
- Any migrated page needs one final URL, one canonical, and a redirect plan for an older indexable URL.
- Product claims must match the supplier specification and the product delivered. Avoid unsupported health, safety, environmental, or performance claims.

## Current status

See `PROJECT_STATUS.md`. It records the 13 July 2026 launch audit and the outstanding hand-off work.
