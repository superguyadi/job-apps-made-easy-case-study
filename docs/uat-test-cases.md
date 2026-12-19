# UAT test cases

User acceptance tests run on the owner's Windows PC and against live job boards on 19 December 2026. Each case is written as a user goal with an expected result, and is marked against what actually happened. Full feature status is in [FEATURES.md](FEATURES.md).

| ID | Scenario | Steps | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| UAT-01 | First start on Windows | Double-click `start.bat` on a PC with no app packages installed | App installs what it needs and opens the home page | Opened in 75 s; later starts about 4 s | Pass |
| UAT-02 | Collect jobs from public-sector boards | Search all 33 roles, at most two result pages per search, on an empty job list | Each board reports jobs read and kept | 11 boards read; for example, GC Jobs 128 read and 34 kept, Nova Scotia 50 read and 11 kept | Pass |
| UAT-03 | Answer a website popup | Choose how to open a site when the app asks, 60 times | Every choice is saved; no answer leaves the site switched on | 60 of 60 choices recorded | Pass |
| UAT-04 | Pause, resume and stop a run | Pause during collection, resume, then stop | Run continues from the same place and stops cleanly | Works; a run paused before this update cannot be resumed | Pass with limit |
| UAT-05 | Recover after a crash | Close the app mid-run, then restart | Saved progress survives | Progress kept | Pass |
| UAT-06 | Rank jobs by match | Open Best matches with 2,243 saved jobs | List is scored and sorted quickly, and hidden jobs are counted | About 2.4 s first load, 0.4 s after, down from about 20 s | Pass |
| UAT-07 | Clean up poor-quality jobs | Open clean-up review and remove ticked jobs | Nothing is pre-ticked; only ticked jobs are removed | Checked in a real browser | Pass |
| UAT-08 | Export jobs | Download the Excel export | Every job appears in a formatted workbook | Works | Pass |
| UAT-09 | Write a tailored resume | Pick a saved job and run the resume writer with the local model | A Word resume and a gap report, every bullet traced to an approved fact | 5 of 5 runs finished in 55 to 72 s; 61 of 61 bullets traced | Pass |
| UAT-10 | Resume quality check | Read the built-in checker's score for each live run | Scores and findings shown for review | Scores 42 to 62 of 100; most findings were missing career evidence | Pass, with follow-up |
| UAT-11 | Refuse a bad settings save | Save invalid settings and AI instructions | Bad save is refused; nothing is erased | Refused, and instructions kept | Pass |
| UAT-12 | Posting dates on LinkedIn and Indeed | Collect from real LinkedIn and Indeed pages | Posting dates recorded | Not yet tested live | Not run |
