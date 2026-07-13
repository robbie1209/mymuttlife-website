# Shopify content migration — controlled workflow

The historical bulk-upload instructions have been retired. Shopify already contains live content and products, the original API version is obsolete, and an unattended upload could create duplicates or expose a long-lived credential.

## Before any write

1. Export or list the current Shopify blogs, article handles, titles, and publication status.
2. Compare the inventory with `src/content/blog` and `shopify-articles`.
3. Review selected articles for accuracy, duplication, internal links, product availability, and claims.
4. Use a supported Shopify API version or a reviewed import tool.
5. Run a dry run and save the proposed create/update plan.
6. Obtain confirmation immediately before creating or updating live content.

## Credential rules

- Never paste an Admin API token into a command that is logged or committed.
- Never store tokens in Git, scripts, Markdown, or shared reports.
- Prefer a narrowly scoped, time-bounded app or an owner-approved Shopify workflow.
- Current repository access does not establish permission to create apps in Shopify Settings.

## Post-migration checks

- One live URL and canonical per article.
- Correct title, meta description, author, publish/modified dates, and hero image.
- No broken or placeholder links.
- Product and collection links resolve to available items.
- Structured data matches visible content.
- Production sitemap remains `https://mymuttlife.co.uk/sitemap.xml`.
