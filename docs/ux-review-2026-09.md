# Job Apps Made Easy: product journey and redesign proposal

Date: 18 September 2026. Status: implemented in September 2026 (Home, Jobs, Websites and Profile navigation). Kept as the review that drove the redesign.

## Product direction

The primary user is a job seeker who wants relevant, usable opportunities from selected employers and job boards. This is an assumption based on the existing matching and resume features. A recruiter would need a separate journey.

Product promise: **Tell us what work you want, add the websites you trust, and find relevant jobs in one place.** Resume matching and tailoring extend that journey after collection works reliably.

Accept a homepage, careers page, listing page, or individual job URL as the starting point. Do not promise universal website support. Finding a careers page, recognizing its technology, and reliably extracting jobs are separate achievements. Show supported, unverified, and unavailable sources honestly.

## Review basis and current friction

Reviewed the scope, architecture and planning documents of the time, `backend/resume/README.md`, the embedded Guide, frontend routing and controls, scraper/discovery/config/match/resume routes, discovery and validation implementation, and intervention handling. This is a documentation and code review, not a fresh reliability benchmark across websites.

| Finding | Evidence | Effect on the journey |
| --- | --- | --- |
| Playbook generation is already automatic on ordinary start | `frontend/js/scraper.js`: `startScrape()` calls `generatePlaybookWithSummary()` | A separate Generate Playbook button implies an unnecessary prerequisite. |
| The Guide still instructs manual generation | `frontend/index.html`: Getting Started | Instructions contradict the simpler existing start flow. |
| Sources have two editing surfaces | Scraper company/aggregator tables and Config control-panel editor | Users cannot tell which is authoritative. |
| Config keeps an in-memory copy; tabs initialize once | `frontend/js/config.js`: `cpData`; `frontend/js/app.js`: `tabInited` | A later full-config save can overwrite changes made through other screens. |
| Add-company discovery and its displayed progress are disconnected | `/companies/add` creates its own background task; `addCompany()` polls the separate `/discover/status` flow | A website may be processing without trustworthy progress or completion feedback. |
| Discovery success does not necessarily mean usable extraction | `discover_company()` records validation failure but subsequently sets `status = "ok"` | A successful operation can be confused with a ready source. |
| Some regional organizations are skipped with an ok result | Early regional/city/utility check in `discovery.py` | Legitimate employer sources need explicit support status instead of implied success. |
| Discovery is stronger than the old plan describes | Current navigation hunter, search fallbacks, search/location/card checks, ATS detection | Reuse these capabilities; the older plan is not the implementation contract. |
| Validation assumptions are tied to the current use case | `validation.py`: Canadian-location gate and default Business Analyst query | Commercial preferences must drive validation instead of inheriting one user's geography and role. |
| Resume parsing exists, onboarding and title suggestions do not follow from it | Match resume parsing; resume evidence repository | Reuse parsing, but build and validate a separate suggestion/review workflow. |

The old scope deliberately excludes accounts, schedules, cloud deployment, and databases. Those are historical MVP boundaries. This proposal does not change the stack or add those capabilities.

## Proposed navigation

**Home · Jobs · Websites · Profile**

Settings and Help sit in the account/menu area. Collection history opens from Home. Resume tailoring opens from a job or Profile, rather than demanding another main navigation tab. Developer diagnostics remain available through a restricted support area in a hosted product and an advanced area in the local edition.

| Screen | Purpose | Primary action |
| --- | --- | --- |
| Home | Search summary, latest results, current collection, websites needing attention | Find jobs; changes to Pause/Resume while collecting |
| Jobs | One searchable list with All jobs and Best matches views | Open job, then visit original posting |
| Websites | Add, validate, enable, and repair sources | Add website |
| Profile | Roles, locations, work preferences, resume, and career evidence | Edit preferences |

Home should show an editable summary such as “Business Analyst and Systems Analyst · Calgary or remote in Canada · 8 websites enabled.” Clicking Edit opens the shared Profile editor. Avoid a second copy of preferences inside Home.

Jobs should prioritize title, employer, location/work arrangement, source posting date when known, match explanation when available, and the original link. Technical flags and raw extraction logs belong in details. First discovered is not the same as posted on.

## First-time journey

### 1. Welcome

Greeting: “Let's find jobs that fit you.” Offer **Set my preferences** and **Use my resume to suggest roles**. Resume upload is optional; manual setup remains a complete path. Existing users see their imported preferences and a review prompt instead of being forced through onboarding again.

### 2. Choose the work

Collect desired job titles, a primary location or region, and remote/hybrid/on-site preference. Put seniority, employment type, excluded terms, and freshness preferences behind Optional preferences. Each field must affect collection or filtering before it is presented as functional; do not add decorative controls.

For resume setup, extract text, propose editable title chips, and show brief reasons tied to actual experience. Suggested titles are suggestions, not automatically enabled searches. Ask the user to confirm the roles. Do not infer preferred location, relocation willingness, salary, or work eligibility from an address or employment history.

If parsing or the language model fails, preserve the uploaded file and offer manual title entry. A collection session must not depend on the resume model being available. Explain where the resume is stored and whether any processing leaves the device; hosted processing requires its own clearly described data choice.

### 3. Choose websites

Offer a small curated set whose current collection support has been tested, plus **Add a website**. Avoid enabling every historical source by default. Ask for a URL, with an optional display name; explain that a company homepage is enough to start discovery.

Save the source promptly and show its own progress: “Finding the careers page,” “Testing search and filters,” “Checking sample jobs.” Setup can continue while discovery runs. Do not ask the user to select URL, form, or hybrid mode.

### 4. Review and find jobs

Show the roles, geography, and enabled/ready websites. Main action: **Find jobs**. Pending websites are visibly excluded from this run and can join a later run when ready. If none are ready, offer the next useful action—finish website setup or select a supported source.

Save onboarding progress and support Back without losing inputs. Keep steps short, with descriptive labels and accessible validation. This follows [W3C guidance on multi-page forms](https://www.w3.org/WAI/tutorials/forms/multi-page/).

## Returning-user journey

1. Open Home and see the last collection result and current search summary.
2. Select Find jobs. The app validates settings, creates its collection plan internally, and starts one run.
3. Watch progress by website and useful results: websites checked, new jobs, updated jobs, and websites needing attention. Display a percentage only when the workload is genuinely known.
4. Browse jobs while collection continues. No tab change or page refresh should be required to see new results.
5. Open a job, read the description and match reasons, and visit the original posting. Tailor resume is a secondary action.
6. Edit preferences from Home or Profile. Changes apply to the next run and refresh matching; an active run retains its original settings.
7. Add another website from Websites and follow its validation status independently.

Illustrative completion copy: “Found 24 new jobs across 6 websites. Two websites need attention.” These numbers are examples, not measured results. Zero results should say whether there were no matching jobs or whether collection could not be verified.

## Add-website journey and discovery contract

Input URL → identify organization and source → locate careers destination → learn navigation → test extraction → show sample → enable for collection.

The source record retains the supplied URL, confirmed careers URL, organization identity, relevant board/tenant path, discovered behavior, validation evidence, and last verified time. A hostname alone is not sufficient identity: ATS hosts can serve many employers, and one employer can use multiple boards.

Discovery should:

1. Normalize the URL and recognize whether it is a homepage, careers landing page, search page, or individual posting. Reuse a verified existing source when appropriate.
2. Follow careers navigation and legitimate linked ATS destinations. Rank search/heuristic fallbacks using employer identity and actual listings, rather than career words alone.
3. Prefer a maintained adapter or structured public job data where available. Otherwise learn URL parameters, form actions, dynamic-page behavior, or a combination.
4. Store an executable navigation recipe: entry URL, keyword/location inputs, submit action, waits, results selectors, pagination/load-more behavior, detail extraction, and supported filters. Classification alone is insufficient.
5. Test with the user's selected roles and geography. Open detail samples, check real descriptions and original links, and test additional results/pagination when present. A valid empty search can still be functional; zero matching jobs is not proof of failure.
6. Keep unsupported filters explicit. If broad collection followed by local filtering is needed, apply resource limits and communicate limitations.
7. Publish Ready only after relevant checks pass. Revalidate when the page changes; retain the last working recipe and evidence instead of promoting an untested repair.

Use separate dimensions for **Included in searches** and **Connection status**. Display states: Checking, Ready, Ready—no current matches, Needs attention, Temporarily unavailable, and Unsupported. Turning a website off does not erase validation history or collected jobs.

Each discovery task needs its own persistent ID and status. Refreshing the page should reconnect to that task. Avoid a single global progress slot for unrelated websites. Bound retries, page visits, and processing time; cancel cleanly and preserve partial evidence.

If the site needs a person, offer “Help connect this website,” “Use another careers URL,” or “Skip for now.” Keep CAPTCHA/login barriers explicit rather than pretending the source succeeded. Private/local network destinations and unsafe redirects must be excluded from arbitrary-URL collection in a hosted service.

## Feature decisions

| Current capability | Decision | Proposed experience |
| --- | --- | --- |
| Generate Playbook | Remove from normal UI; retain internal planner and advanced preview | Find jobs creates a current plan automatically. |
| Start Scrape | Keep; rename and centralize | Find jobs on Home, with the same run controller wherever shown. |
| Pause, Resume, Stop | Keep; clarify | Pause preserves work; Stop ends this run and retains collected jobs. Offer a new run even when a paused run exists. |
| Retry Failed / retry fixed | Merge | Retry affected websites from the run summary or website detail. |
| Company Pages and Aggregator Sites | Merge management | One Websites list; company/job-board type becomes a filter. |
| All On / All Off | Keep as secondary bulk actions | Enable all / Disable all with explicit all-versus-selected scope. |
| Add Company / Config Add Site | Merge | One URL-first Add website form and discovery path. |
| Discover / Re-discover / batch discovery / skipped rediscovery | Merge entry points | Automatic check on add; Check again on website detail; selected bulk check for advanced use. |
| Add Pattern / form setup / locale overrides | Move | Advanced connection details or guided repair, hidden during normal setup. |
| Scraper jobs and Job Match table | Merge | Jobs with All jobs and Best matches views. Matching is optional. |
| Match weights and custom keywords | Simplify | Shared Profile; technical scoring weights remain advanced. Explain scores as relevance signals, not hiring probabilities. |
| Resume uploads and parsing | Keep and unify | One saved resume reused for suggestions and matching. |
| Resume Builder and evidence repository | Keep as later journey | Tailor from a job; request missing timeline/evidence only when needed. Resume upload alone is not a verified evidence repository. |
| Analyze Quality and two expired checks | Merge user surface | Job quality/availability status; choose lightweight/browser checks internally. Archive questionable jobs with recovery rather than immediately delete. |
| Polish & Export Excel / ODS downloads | Keep and consolidate | Export on Jobs, with visible filter scope and format choice. |
| Failure dashboard, site health, intervention queue | Merge | Website health plus an actionable Needs attention summary on Home. |
| Session history | Keep | Collection history reached from Home, with settings snapshot and source outcomes. |
| Config | Split and retire as a primary tab | User preferences in Profile; connection details in Websites; technical settings in Advanced. |
| Guide | Move and rewrite | Contextual help and short task tutorials; developer map lives in project docs. |
| Debugger, agent scans, goals, proposals, error logs | Move out of main journey | Support/advanced diagnostics. Automated repairs need evidence and rollback. |
| Agent Chat | Defer as a customer feature | Existing developer-agent chat does not yet establish a reliable job-search assistant. |
| Restart server | Remove from primary customer navigation | Local advanced maintenance action. |

This use of secondary screens for technical controls follows [progressive disclosure guidance](https://www.nngroup.com/articles/progressive-disclosure/). Removing a button does not require deleting its underlying capability.

## Commercial readiness and release order

**Phase 1 — Repair the core flow.** Reconcile Guide instructions, remove manual playbook generation from the normal journey, connect add-site tasks to accurate progress, separate discovery from readiness, prevent stale whole-config writes, and keep job/source views current. Consolidate the existing controls before adding more features.

**Phase 2 — Introduce the journey.** Add Home/Jobs/Websites/Profile, resumable onboarding, optional resume suggestions, shared preferences, a URL-first website form, job-level tailoring, and a single export action. Migrate existing configurations and retain an advanced route to existing tools.

**Phase 3 — Establish collection reliability.** Persist website recipes and runs, snapshot run preferences, verify extraction quality and pagination, deduplicate by stable posting identity, recover checkpoints, bound retries, and distinguish empty/blocked/unsupported outcomes. Adapt Canadian-specific quality gates to each supported market. Test URL, form, hybrid, dynamic, redirected ATS, and empty-result cases using maintained fixtures and repeatable live checks.

## Acceptance criteria

- A first-time user can set roles and location, add a URL, and start a collection without learning playbooks, ATS names, or URL templates.
- Manual setup works without a resume or running language model. Suggested titles remain editable and require confirmation.
- Preferences edited from Home and Profile stay consistent; a website toggle cannot be overwritten by an old Config copy.
- Every added website has reconnectable progress and a truthful terminal status.
- One Find jobs action performs preflight, planning, and collection without duplicate runs.
- Refresh, pause, resume, and stop preserve the documented job and run state. Starting afresh is always an explicit option.
- Ready means demonstrated extraction, with dated evidence and disclosed unsupported filters. A pattern or ATS match alone is insufficient.
- One failed website does not prevent useful results from healthy websites.
- Zero results, no matches, blocked access, and extraction failure are distinct outcomes.
- Unknown posting dates and uncertain match scores remain visibly uncertain.
- Migrated sources, preferences, jobs, and resume evidence remain accessible.
- New forms and actions work by keyboard; errors are attached to fields and progress updates are accessible.

Measure onboarding completion, time to first usable job, website validation success, jobs with usable descriptions and links, duplicate rate, manual intervention rate, and recovery success. Segment by source type and geography. Treat the percentages in the old discovery plan as aspirations until measured against a defined test set.

Recommended next implementation: Phase 1, followed by onboarding and shared preferences. A new layout should sit on top of reliable state transitions and collection behavior.
