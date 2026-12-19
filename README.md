# Job Apps Made Easy

A local job-search assistant I designed and ran as product owner and business analyst.
It collects postings from the job boards and employer sites I choose, ranks them against my
resume, and writes a tailored resume for one job using only career facts I have confirmed.

I wrote the requirements, acceptance criteria and test cases, directed AI coding agents
(Claude, ChatGPT) to build each change, and accepted or rejected the work through user
acceptance testing on my own PC. Everything runs locally: job data, resumes and the AI model
never leave the computer.

> This repository is the public case study: the analysis documents and annotated
> screenshots. The source code is kept in a private repository and is available on
> request. The screenshots use made-up sample jobs.

## The problem

- Public-sector and company job sites each have their own search page, so checking them
  all by hand is slow and easy to get wrong.
- Tailoring a resume for each posting takes a long time, and general AI tools tend to
  invent experience.
- A job search and a career history are private, so they should stay on my computer.

## Results (UAT, 19 December 2026)

| Measure | Before | After |
|---|---|---|
| App starts on Windows with a double-click | Not possible | First start 75 s, then about 4 s |
| Job boards read in a run | 4 of 11 | 11 of 11 |
| Boards switched off without my say | 4 | 0 (60 of 60 popup choices recorded) |
| Visits to one board per run | Up to 33 | 1 |
| Best-matches load time (2,243 jobs) | About 20 s | 2.4 s first load, 0.4 s after |
| Resume runs that finish | Every live run errored | 5 of 5, in 55 to 72 s |
| Resume bullets traced to a confirmed fact | Not measured | 61 of 61 |

## How it works

![Step 1: set job titles and locations](docs/screenshots/01-preferences.png)

![Step 2: add websites to search](docs/screenshots/02-websites.png)

![Step 3: collect jobs](docs/screenshots/03-find-jobs.png)

![Step 4: review and rank the results](docs/screenshots/04-jobs-and-ranking.png)

![Step 5: build a resume for one job](docs/screenshots/05-targeted-resume.png)

Behind the screens: roles, places and sites → search plan → a visible browser visits each
site → saved jobs → match score → chosen job → five AI steps on a local Ollama model, using
only confirmed evidence → Word resume and a gap report.

## BA work in this repo

| Document | What it shows |
|---|---|
| [Project charter](docs/PROJECT_CHARTER.md) | Problem, goals with baselines and targets, scope, principles, risks |
| [Requirements traceability](docs/requirements-traceability.md) | Each goal traced to features, automated tests and UAT evidence |
| [UAT test cases](docs/uat-test-cases.md) | 12 scenarios with expected and actual results |
| [Defect log](docs/defect-log.md) | 7 defects, their impact, the fix and how each was verified |
| [Feature list](docs/FEATURES.md) | Every feature with its tested status and known limits |
| [UX review](docs/ux-review-2026-09.md) | Current-state friction findings that drove the navigation redesign |
| [Website discovery process](docs/discovery-process.md) | Process design and quality gates for adding a new job site |
| [Status and next steps](docs/status.md) | Current status, next steps and milestones |

## Built with

Python, FastAPI, Camoufox (Firefox-based browser automation), Ollama with a small local
model, python-docx, plain HTML and JavaScript with Tailwind, and an MCP server with eight
tools so an AI assistant can drive the app. More than 400 automated tests guard the main flows.

## Source code

The code is private. I'm happy to walk through it or share access on request.
