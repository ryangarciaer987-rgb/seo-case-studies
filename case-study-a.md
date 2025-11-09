# Case Study A: programmatic integration pages at a B2B HR-analytics SaaS

*Anonymized. No client name, domain or exact internal figures. The method and the shape of the results are real; numbers are rounded so the client stays unidentifiable.*

**Context.** B2B SaaS in HR analytics, 2025. I was the SEO lead on a five-month engagement: templates, copy, dev tickets, and release verification. The team had a healthy blog and a product that integrated with a long list of payroll, ATS and HRIS tools, and almost none of those integrations had a page worth ranking.

## Where it started

Baseline: about 9.4k organic sessions a month and 61 signups a month from organic. The site had:

- **Faceted index bloat.** Filters and combinations had produced over a thousand junk URLs sitting in the index, eating crawl budget and diluting the rest.
- **No integration pages.** The product connected to dozens of tools, but the only pages mentioning them were a help-center article and a single "integrations" list page.
- **Weak comparison pages.** 22 comparison pages existed, mostly feature tables with no angle, no pricing context, no answer to "which one would I pick".
- **No buying-intent structure.** Blog traffic was decent; almost none of it mapped to a page that could convert.

## What I did

**Weeks 1–2: index cleanup.** De-indexed 1.2k faceted junk URLs, fixed canonicals, and rebuilt the sitemap around real content. Crawl budget on the integration templates later was the payoff.

**Weeks 2–10: the integration template system.** I built a data model from the product's real integration data: what each connector syncs, in which direction, on what schedule, with which fields. From that, one template with a strict spec:

- H1 and title built around `[Tool] + HR analytics` with the actual job in the subtitle
- a "what syncs" table generated from product data, not invented
- a setup walkthrough with screenshots
- 2 use-case sections tied to the tool's real workflow
- an FAQ with schema
- internal links to sibling integrations and one product page
- a single CTA repeated twice, no link soup

180 pages were produced this way, all copy reviewed by me, all data blocks checked against the source.

**Weeks 6–14: comparison pages.** Rewrote the 22 that existed around decision criteria: who each tool fits, price bands, what breaks when you switch, and when the user should *not* pick the product. Also added pricing context that most competitors avoid.

**Weeks 14–20: release verification.** Every template batch was checked live after deploy: indexation, canonicals, schema validity, internal links, and 404s. I wrote the dev tickets for template bugs and verified each fix. This part is unglamorous and it's where programmatic pages usually fail.

## Results

Five months, vs. the same period a year earlier.

| Metric | Before | After | Change |
|---|---|---|---|
| Organic sessions / mo | 9.4k | 16.8k | +79% |
| Organic signups / mo | 61 | 148 | +143% |
| Organic-influenced MRR | ~$4.1k | ~$12.9k | ~+215% |
| Indexed URLs | ~3.2k | ~2.0k | −38% (intentional) |

MRR is influenced, not attributed: signups that started from organic and converted later. It's the metric the client watched, so it's here, with that caveat attached.

## What didn't work

- The first 40 integration pages were too long. They ranked but converted badly; trimming the setup section and moving the "what syncs" table above the fold helped more than any new section.
- I underestimated how often integration data goes stale. Two connectors changed their field names mid-project and the pages were wrong for a week until I added a data check to the release process.

## How I measured

GA4 for sessions and signups (organic channel, same window year over year). Search Console for indexation. Product data for the integration tables. MRR from the client's billing system, organic-influenced attribution. Figures rounded.

## Questions people ask

**Why anonymized?** The client's contract requires it. Redacted dashboards and a live walkthrough are available.

**Can the numbers be verified from the outside?** No. What is checkable is the method: the template spec, the cleanup, the release checks, and the mistakes above. I'm happy to go through the redacted reports on a call.

**Was it all one person?** The templates, copy, dev tickets and release verification, yes. The product data model was validated with the client's integration engineer.
