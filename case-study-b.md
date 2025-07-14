# Case Study B: a subscription store whose blog drove traffic but not revenue

*Anonymized. No client name, domain or exact internal figures. Rounded numbers, real method and direction.*

Subscription e-commerce, 2024 into 2025. Seven months of hands-on SEO, overlapping with a second engagement. The team knew the blog worked; they didn't know it was the only thing working.

## What was actually wrong

The blog drove about 80% of organic traffic and 6% of revenue. That gap is the whole story. The commercial pages were thin, competing with the blog for the same queries, and the blog posts themselves were a cannibalization museum: 40 posts covering maybe 9 real topics, each split across four or five URLs.

The rest of the audit was ordinary:

- Money pages (product, pricing, collections) had mobile LCP of 4.1s.
- Product pages were copied manufacturer copy with no differentiation.
- Internal links pointed from posts to other posts, almost never to commercial pages.
- No revenue attribution by landing page, so nobody could see the 80/6 split until we built it.

## What I changed

**Measurement:** joined GA4 to Shopify so every organic landing page had a revenue number next to it. That single report did more than any audit doc.

**Consolidation:** merged 40 cannibalized posts into 9 hub pages, carrying over the best content from each and redirecting the rest. The hubs then got internal links to the matching commercial pages, two or three each, with contextual anchors.

**Commercial pages:** rewrote product and collection pages around the actual buying decision (ingredients, subscription terms, shipping, comparison to the next tier up) instead of manufacturer copy. Added comparison sections to the pricing page.

**Performance:** money-page LCP from 4.1s to 2.2s on mobile: image compression, lazy-loading below the fold, preloading the hero, removing two third-party scripts.

**Ongoing:** monthly pruning of posts that lost their hub, and a content cadence that only produced posts with a defined commercial target.

## Results

After seven months, against the baseline month:

| Metric | Before | After | Change |
|---|---|---|---|
| Organic sessions (indexed) | 100 | 131 | +31% |
| Organic revenue (indexed) | 100 | 222 | +122% |
| Organic share of total revenue | 6% | 19% | +13 pts |
| Money-page LCP (mobile, p75) | 4.1s | 2.2s | −46% |

The point I'd make to the client: sessions grew 31% while revenue grew 122%. That's not a traffic win, it's a mix win. The blog stopped being the destination and became the feeder.

Attribution caveat, stated plainly: GA4 and Shopify, last-touch. Subscription revenue is recurring, so a signup in month 3 shows up as revenue later. Last-touch overstates organic for direct-return visitors and understates it for email. The direction is solid; the exact multiplier is not.

## What didn't work

- Two of the nine hubs lost rankings for a few weeks after the merge. The redirects were right; the merged content was thinner than the best original post. Fixed by folding in more of the original material.
- A first pass at rewriting product pages over-stuffed keywords. Rewritten a second time around questions, which worked.

## How I measured

GA4 sessions, Shopify revenue joined by landing page, index of 100 at baseline. LCP from CrUX field data, mobile, p75. Figures rounded to keep the client non-identifiable.

## Common questions

**Why anonymized?** NDA. Method, tooling and the shape of the results are shareable; the client isn't.

**Can it be verified?** Not from the outside. I can walk through the redacted reports live and answer detailed follow-ups.

**Was this full-time?** No, seven months overlapping with another engagement. The consolidation and page rewrites were mine; the performance fixes were implemented by the client's dev from my specs and verified by me.
