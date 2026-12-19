# Features: Job Apps Made Easy

Version 1.0, 19 December 2026. The goals and limits behind this list are in
[PROJECT_CHARTER.md](PROJECT_CHARTER.md).

**How to read the status**

- **Works:** tested on the owner's Windows PC, with the evidence given.
- **Works with limits:** usable, with a known gap described next to it.
- **Not tested:** the code exists, but nobody has checked it in this round.

"Live" means tested against real websites or a real local AI model. Everything else was
tested with automated tests or made-up pages.

## 1. Starting the app

| Feature | What it does | Status |
|---|---|---|
| Double-click `start.bat` | Installs what the app needs the first time, then opens http://127.0.0.1:8000 | Works. First start 75 seconds, later starts about 4 |
| Scraper browser | Uses the separately downloaded Camoufox browser; the app still starts, and says so, when it is missing | Works, live |
| Restart button | Restarts the server from the page | Not tested |

## 2. Collecting jobs (Home)

| Feature | What it does | Status |
|---|---|---|
| Find jobs | Plans visits from your roles, places and websites, then visits each site in a visible browser | Works, live |
| Pause, resume, stop | Stops between jobs and continues from the same place | Works. A run paused before this update cannot be resumed |
| Skip a site | Skips the rest of the current site | Works |
| Retry affected websites | Runs again only the sites that failed in the last run | Works |
| Website popup choices | Lets you say how a site should be opened. No answer now leaves the site switched on | Works, live: 60 of 60 button presses were recorded correctly |
| Recovery after a crash | Saved progress survives a closed app or a browser that dies | Works |
| Title filter | Keeps jobs that match your roles and leaves out unrelated ones | Works with limits: some loosely related titles still get through |
| Canada filter | Keeps Canadian jobs; unclear locations are kept and marked for review | Works |
| Daily collection | A scheduled task runs every morning and writes a report with the day's new jobs, a log, and a list of sites or data to check. Uses no AI | Works with limits: you must be signed in to Windows |
| Posting dates | Records the posting date where the site gives one | Works with limits: Indeed and LinkedIn dates were not checked on real pages |

### Job boards, checked live on 19 December 2026

All 33 roles were searched, at most two result pages per search, with an empty job list.
"Kept" is the number that matched your roles, after the last change to the title filter.

| Board | Read | Kept | Note |
|---|---|---|---|
| GC Jobs | 128 | 34 | Some postings only link to another employer's site |
| Government of Alberta | 50 | 6 | |
| Nova Scotia | 50 | 11 | |
| BC Hydro | 50 | 0 | |
| City of Toronto | 31 | 2 | |
| Ontario Public Service | 20 | 6 | |
| PHSA | 20 | 3 to 4 | The site repeats jobs between pages, so one run can miss a few |
| Manitoba Hydro | 17 | 1 | Address updated on 19 December 2026; the old one had stopped working |
| City of Windsor | 15 | 1 | |
| Township of Langley | 3 | 0 | |
| SGI | 1 | 0 | |

All 11 boards are switched on. On 19 December 2026 the owner approved switching on Alberta, GC Jobs,
BC Hydro and Langley, which had been marked to skip, and the new Manitoba Hydro address.

## 3. Websites

| Feature | What it does | Status |
|---|---|---|
| Add a website or company | Takes an address, looks for the careers page and checks that it can be read | Works with limits: only tested with made-up pages |
| Switch sites on or off | Changes one entry only, even when two share an address | Works |
| Find careers pages for many companies | Searches the web for each company's careers page | Not tested live |
| Guided setup | You show the app how to search a site, and it remembers | Works with limits: only tested with made-up pages |
| Signed-in sites | Opens a window where you sign in yourself, and keeps that session | Not tested |

## 4. Jobs

| Feature | What it does | Status |
|---|---|---|
| Browse, search and filter | Lists all saved jobs (2,243 today) with details | Works |
| Best matches | Scores every job against your resume, years of experience and keywords, and says how many it hides | Works. About 2.4 seconds the first time and 0.4 after that, down from about 20 |
| Excel export | Downloads every job as a formatted workbook | Works |
| Clean-up review | Flags poor-quality jobs. Nothing is ticked for you, and only ticked jobs are removed | Works, checked in a real browser |
| Expired listings | Checks whether saved jobs are still online | Works with limits: only tested with made-up pages |

A match score is a way to sort the list, not a prediction. Most scores are now below 60, so a
minimum score of 20 to 30 is more useful than the saved 10. French postings score low.

## 5. Profile

| Feature | What it does | Status |
|---|---|---|
| Roles and locations | Saves what you are looking for, and warns if another screen changed it first | Works |
| Resume for matching | Reads DOCX, PDF or text, kept on the local PC | Works |

## 6. Resume writer

| Step | What it does | Status |
|---|---|---|
| Choose a job | Takes a saved job, pasted text or an uploaded file (Word, PDF, ODT, RTF, text, Excel, CSV, HTML, JSON) | Works |
| Career evidence | Uses only facts from your career evidence file | Works |
| Strengthen your resume | Asks about gaps before writing, and you confirm each answer | Works with limits: not tested with a live AI model |
| Write the resume | Reads the job, chooses facts, writes, checks, then builds a Word file | Works, live: 5 of 5 runs finished in 55 to 72 seconds |
| Gap report | Lists what the job asks for that your evidence does not show | Works |
| Review and correct facts | Shows facts, and saves changes to a new copy | Works |

**Truthfulness.** In the five live runs, all 61 bullets and all 5 summaries traced back to
approved facts.

**Quality.** The app's own checker marked all five resumes as needing more work, with scores
from 42 to 62 out of 100. Most findings were about experience that is missing from the career
evidence. The scores vary between runs, so read every draft before you use it.

**AI model.** The live runs used `qwen3.5:4b`, which is the default since 19 December 2026. It runs
fully on the local graphics card. For very long postings, the least
relevant lines are left out and the report says so.

## 7. More

| Feature | What it does | Status |
|---|---|---|
| Settings | Edits roles, sites, places, search patterns, AI instructions and app settings. A bad save is refused | Works |
| Diagnostics | Shows failures, sessions and unusual results | Works |
| Help | Explains the screens as they are today | Works |
| Self-improving agent and chat | Looks for problems and suggests fixes using a local AI model | Works with limits: it now uses `qwen3.5:4b` and answers a question, but its suggestions were not tested |
| MCP connection | Lets an AI assistant on the same PC read the app's data | Not tested |

## What changed in this round

1. The app can be started on Windows by double-clicking `start.bat`.
2. Sites are no longer switched off because a page was empty or a popup was not answered.
3. The public-sector boards are read properly, with one visit per board instead of up to 33.
4. Runs can be paused, resumed, retried and recovered without skipping the wrong site.
5. The resume writer finishes. Before, every unmodified live run stopped with an error.
6. Saving AI instructions no longer erases them, and other bad saves are refused.
7. Best matches is faster and separates good jobs from poor ones better.

## Suggested next steps

1. Add career evidence for the most common gaps. This should raise resume quality the most.
2. Test the guided questions with a live AI model.
3. Check Indeed and LinkedIn posting dates on real pages.
4. Limit the matching settings to sensible values.
5. Decide whether the self-improving agent is still wanted, and remove it if not.
