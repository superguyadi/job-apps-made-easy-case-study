# Status and next steps

Goals are in the [project charter](PROJECT_CHARTER.md); each feature's tested status and known
limits are in the [feature list](FEATURES.md).

## Where it stands (19 December 2026)

- The app starts on Windows with a double-click, and all 11 job boards are read in a run.
- A daily collection runs on a schedule and writes a short report of new jobs and sites to check.
- Title filtering stays rule-based. On 36 labelled titles the rules got 36 right, while a small
  local model got 28.

## Next

- More career evidence for the most common gaps found in job descriptions.
- Guided gap questions tested with a live model.
- Posting dates checked on real Indeed and LinkedIn pages.
- Limits for the matching settings.

## Milestones so far

- **September 2026, customer journey redesign.** Navigation cut from seven developer tabs to Home,
  Jobs, Websites and Profile, based on the [UX review](ux-review-2026-09.md). Website checks now
  report partial results honestly, and stale settings saves are refused instead of overwriting.
- **October 2026, job description reference.** 4,919 distinct job descriptions (3,993 core BA)
  compiled from saved scrapes into 83 BA activity categories. Career evidence covered 54 directly,
  23 partly and 6 not at all; the gaps became guided questions in the resume writer. No claims
  were added to the career evidence without confirmation.
- **December 2026, dependable on Windows.** See the [requirements traceability](requirements-traceability.md),
  [UAT test cases](uat-test-cases.md) and [defect log](defect-log.md).
