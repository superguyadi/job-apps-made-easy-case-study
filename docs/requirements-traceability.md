# Requirements traceability

Each goal in the [project charter](PROJECT_CHARTER.md) traces to the features that deliver it, the automated tests that guard it, and the live evidence from user acceptance testing (UAT) on 19 December 2026.

| ID | Goal and measure | Target | Features | Automated tests | UAT evidence | Status |
|---|---|---|---|---|---|---|
| G1 | **It starts.** Double-clicking `start.bat` opens a working app | Works first time | Launcher, first-run install | `test_launcher.py` (6) | First start 75 s, later starts about 4 s | Met |
| G2 | **Collection is trustworthy.** Enabled boards that return jobs | 9 of 11 | Board adapters, retry affected sites | `test_boards.py` (25), `test_source_validation.py` (17) | 11 boards read live; 4 switched off by an old popup fault, pending owner decision | Partly met |
| G3 | **No silent loss.** Boards switched off without the owner choosing it | 0 | Website popup choices, run control | `test_run_control.py` (26), `test_run_control_api.py` (34) | 60 of 60 popup choices recorded correctly; no answer leaves the site on | Met |
| G4 | **Collection is efficient.** Repeat visits to one page in a run | 1 per board | Search plan | `test_intake_sites.py` (3), `test_daily_scrape.py` (9) | One visit per board instead of up to 33 | Met |
| G5 | **Jobs are usable.** New jobs with a 300+ character description | 95% | Intake clean-up, title and location filters | `test_intake_cleanup.py` (6), `test_intake_titles.py` (8), `test_intake_locations.py` (11) | Baseline 2,063 of 2,243 (92%) | Open |
| G6 | **Jobs are dated.** New jobs with a known posting date | 80% | Date capture | `test_intake_dates.py` (10) | Works on public-sector boards; Indeed and LinkedIn not yet checked live | Open |
| G7 | **Resumes are truthful.** Bullets traceable to a confirmed fact | 100% | Confirmed-evidence model, policy checks | `test_resume_policy.py` (5), `test_resume_alignment.py` (31), `test_resume_repository.py` (8) | 61 of 61 bullets and 5 of 5 summaries traced to approved facts | Met |
| G8 | **Resumes get finished.** Runs ending in a DOCX or a clear reason | Every run | Resume pipeline, export | `test_resume_fix_pipeline.py` (24), `test_resume_export.py` (4) | 5 of 5 live runs finished in 55 to 72 s | Met |

## How to read this

- **Met:** the target is reached and backed by both a test and live evidence.
- **Partly met / Open:** the feature works, but the measured result is still below target. The [feature list](FEATURES.md) explains the known limits.
