# Website discovery process

## Product journey

The user should be able to paste any page from an employer website and receive one clear outcome:

1. The app identifies the employer and preserves the submitted URL as the starting point.
2. It follows the employer's navigation, sitemap, redirects, and ATS links to locate a reusable job-listing or job-search page.
3. It proves that the destination contains job cards or job-search controls.
4. It identifies the ATS and chooses the least fragile collection method: public API, stable listing URL, form submission, or browser navigation.
5. It runs a small extraction and shows sample titles before marking the source **Ready**.
6. If any stage fails, the source remains **Needs attention** with the failed stage and a useful reason. It must never silently save a guessed page.

This makes adding a source a single guided process: **Paste URL → Find jobs → Verify sample → Save and scrape**.

## Technical process

The pipeline now treats discovery as an evidence-based sequence:

`submitted page → candidate discovery → URL quality gate → rendered-page validation → ATS/interaction plan → sample scrape → saved source`

Every discovery route uses the same quality rules. Search results, sitemap entries, navigation links, redirects, and heuristic paths cannot bypass validation.

The URL quality gate rejects:

- documents such as PDFs and spreadsheets;
- 404 and not-found routes;
- product, shop, news, blog, and media pages;
- individual job adverts when a recurring listing is required.

Rendered-page validation requires multiple job links/cards or a job-search control combined with career-page language. A successful HTTP response by itself is no longer considered proof.

## Failure review and repairs

| Employer | Recorded failure | Repaired source |
|---|---|---|
| FortisAlberta | Discovery saved one job advert | SuccessFactors **View All Jobs** listing |
| Government of BC | Discovery metadata pointed to a PDF | Official current job postings landing page |
| Ontario Health | Old `/careers` route no longer represented the current flow | Current `/about/work/careers` page |
| SickKids | Obsolete PeopleSoft URL on port 8001 timed out | Current SickKids careers and opportunities page |
| RONA | `jobsite` product page was mistaken for jobs | Current RONA careers listing site |
| UHN | Saved `PageNotFoundError` redirect | Current UHN corporate careers page |

The repaired sources are intentionally marked **Needs attention** until a sample scrape succeeds. A current canonical page fixes navigation, while extraction readiness still needs independent proof.

## Further improvements

The next reliability layer should store a versioned source plan for each employer: canonical entry page, final listing page, ATS family, interaction steps, extraction adapter, last verified time, sample results, and failure history. ATS adapters should use public structured endpoints where available and browser automation only for form or hybrid flows.

Scheduled health checks should retest a small sample and automatically move a source from **Ready** to **Needs attention** when its final URL, page structure, or extraction result changes. The repair process should rerun discovery from the canonical employer page instead of repeatedly retrying a stale listing URL.
