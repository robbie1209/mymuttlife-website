# Project status — 13 July 2026

## Role of this repository

This is now an archive, editorial source, and migration toolkit. Shopify is the live commerce platform for `mymuttlife.co.uk`.

## Confirmed state

- `mymuttlife.pages.dev` is online and was previously emitting canonicals for the Shopify domain. The repository now defaults to its own staging origin and emits `noindex, nofollow`.
- The former Cloudflare tunnel host returns an error and is not a supported deployment target.
- Google Analytics is installed on Shopify. This Astro build does not receive a production measurement ID by default.
- Shopify owns the production sitemap at `/sitemap.xml`.
- The old documentation that instructed maintainers to repoint the retail domain to Astro was unsafe and has been retired.
- Dependencies were updated to Astro 7, Tailwind CSS 4.3 and `ws` 8.21; `npm audit` reports zero known vulnerabilities and the 88-page static build passes.

## Do not do

- Do not attach `mymuttlife.co.uk` to Cloudflare Pages or a local tunnel.
- Do not submit `sitemap-index.xml` from this project to Search Console.
- Do not run the legacy Shopify upload scripts without first reviewing the live article inventory and receiving confirmation for the write.

## Next content work

1. Inventory Astro articles against live Shopify blog handles.
2. Select only useful, accurate, non-duplicative articles for editorial review.
3. Publish through Shopify using a reviewed import or approved app workflow.
4. Add redirects only for URLs that were previously indexable and have a genuine replacement.
5. Update time-sensitive medical, legal, pricing, and product claims before publication.
