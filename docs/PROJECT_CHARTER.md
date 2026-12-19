# Project charter: Job Apps Made Easy

Version 1.1, 19 December 2026.

Feature-level detail and test status are in [FEATURES.md](FEATURES.md).

## Purpose

Job Apps Made Easy is a private, local app that collects job postings from chosen
websites, helps its owner find the relevant ones, and writes a tailored resume for a
chosen job using only facts the owner has confirmed.

**Promise:** tell it what work you want and which sites to search, and it gives you
relevant jobs in one place and a truthful, tailored resume for each one you pick.

## The problem

- Public-sector and company job sites each have their own search page, so checking them
  all by hand is slow and easy to get wrong.
- Tailoring a resume for each posting takes a long time, and general AI tools tend to
  invent experience.
- Job search and career history are private, so they should stay on the owner's computer.

## Who it is for

One person, running it on their own Windows PC. The current search is for analyst, IT
support, coordinator and administrative roles in Canada, mostly at public-sector employers.

## Goals and how we measure them

Baselines come from the app's saved data on 18 December 2026.

| Goal | Measure | Baseline | Target |
|---|---|---|---|
| It starts | Double-clicking `start.bat` opens a working app | Not possible: Python packages missing, bundled environment is for Linux | Works first time |
| Collection is trustworthy | Enabled job boards that returned jobs in the last run | 4 of 11 boards visited (9 October) | 9 of 11 |
| No silent loss | Enabled boards switched off without the owner choosing it | 4 | 0 |
| Collection is efficient | Repeat visits to the same page in one run | Up to 33 per board, one per job title | 1 per board where the site has no search link |
| Jobs are usable | Saved jobs with a description of 300+ characters | 2,063 of 2,243 (92%) | 95% of new jobs |
| Jobs are dated | Saved jobs not flagged "posting date unknown" | 243 of 2,243 (11%) | 80% of new jobs |
| Resumes are truthful | Resume bullets traceable to a confirmed fact | Enforced by code | 100%, always |
| Resumes get finished | Runs that end in a downloadable DOCX or a clear reason | Last recorded run was cut off by a restart | Every run |

**Progress on 19 December 2026**

- `start.bat` starts the app on Windows.
- All 11 boards can be read, and all 11 are switched on.
- Known boards are visited once per run instead of up to 33 times.
- Five of five final resume runs finished with every line traced to a confirmed fact. The app's
  own checker still asked for more work on all five.

## Scope

**In scope**

1. Collecting jobs: choosing roles, places and websites, then find, pause, resume and stop.
2. Jobs list: search, filter, details, match score, Excel export, quality clean-up.
3. Websites: adding a site, checking it, and showing honestly whether it works.
4. Resume writer: job description in, evidence questions, tailored DOCX, gap report.
5. Career evidence: importing, reviewing and correcting confirmed facts.
6. Running it: start, restart, settings, diagnostics and help.

**Out of scope for now:** cloud hosting, accounts, a database server,
automatic applications, email or calendar connections, scheduled scraping, batch resumes,
PDF export, mobile layout, new frontend frameworks.

## Principles

1. **Truth first.** No invented experience, dates, titles or qualifications. Job postings
   never become candidate facts.
2. **Say what happened.** "No matching jobs", "blocked" and "could not read the page" are
   different results and must look different.
3. **Nothing is lost silently.** Sites, jobs and evidence are never dropped without the
   owner choosing it, and bulk changes keep a backup.
4. **Private by default.** Data and the AI model stay on the owner's computer.
5. **Respect websites.** No CAPTCHA solving; blocked sites are reported, not forced.
6. **Simple to run.** No developer knowledge needed for everyday use.

## How it works

`control_panel.txt` (roles, places, sites) → search plan (`playbook.json`) → visible
browser visits each site → `jobs.json` → Jobs list and match score → chosen job →
five AI steps on a local Ollama model, using confirmed evidence → DOCX and gap report.

The app is a FastAPI server with a plain HTML/JavaScript page at http://127.0.0.1:8000.

## Delivery plan

| Milestone | Outcome |
|---|---|
| M1. Runs on Windows | Installs and starts with a double-click; test suite runs on Windows |
| M2. Trustworthy collection | No silent switch-offs, fewer repeat visits, honest results per site |
| M3. Reliable resumes | Writer works with an installed model, gives clear errors, always finishes |
| M4. Better matching | Scores separate good from poor fits; dates captured |
| M5. Tidy product | Help, docs and screens match what the app does |

## Roles

- **Product owner and business analyst (me):** sets priorities and targets, writes requirements
  and acceptance criteria, confirms career facts, runs UAT and approves every release.
- **AI assistant (Claude):** drafts plans and status reports for review.
- **AI testing agents:** exercise features on an isolated copy and report evidence.
- **AI coding agents:** make scoped fixes, each with a regression test.

## Working rules

- Testing happens on a copy. Changes reach the real folder only after the suite passes.
- Replaced files are backed up first.

## Risks

| Risk | Response |
|---|---|
| Job sites change or block automation | Report status per site, keep adapters small, never bypass blocks |
| Small local model writes weak text or runs slowly | Keep facts outside the model's control; show quality findings |
| Limited local hardware | Pick a small model that fits; explain any switch |
| Losing working changes | Backups before edits; source now kept in Git |
| Saved jobs go stale (newest collected 9 October) | Show dates honestly; check for expired postings |
