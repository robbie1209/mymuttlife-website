# Content-to-store map

Updated 13 July 2026.

## Platform decision

Shopify at `mymuttlife.co.uk` is the single indexable customer journey for products and retail content. The Astro site at `mymuttlife.pages.dev` is a non-indexable editorial reference only.

This avoids split authority, competing canonicals, duplicate analytics, and two production stacks.

## Highest-value content paths

| Search intent | Shopify destination | Commercial bridge |
| --- | --- | --- |
| dog car travel and rear-seat protection | Travel and car-safety collection plus the existing car-travel guide | Car-seat extenders, hammocks, covers, restraints, water bottles |
| interactive dog toys UK | Toys and enrichment collection | Fetch toys, snuffle mat, lick mats, treat toys |
| dog walking essentials | Leads and harnesses collection | Training lead, reflective lead, hands-free lead, harness, poo bags |
| dog beds and senior comfort | Beds collection and bed-size guide | Orthopaedic and calming beds, fleece blanket |
| dog grooming at home | Grooming collection | Brush, paw cleaner, towel, shampoo, shower brush |
| dog feeding and enrichment | Bowls and feeding collection | Raised bowl, slow feeder, lick mats, travel bowls |

## Migration guardrails

1. Check whether a matching Shopify article and handle already exist.
2. Review the article for accuracy, useful first-hand value, and unsupported product or health claims.
3. Preserve the strongest existing Shopify URL; do not create near-duplicate posts.
4. Use contextual links to specific products or collections, not generic repeated home-page links.
5. Add a redirect only when an old URL was indexable and a close replacement exists.
6. Keep the Astro reference deployment non-indexable.

## Current priorities

- Improve the high-impression travel product pages that already earn organic clicks.
- Strengthen the toys collection for the `interactive dog toys UK` query.
- Publish category guides only after the corresponding collection, inventory, shipping promise, and returns policy are launch-ready.
