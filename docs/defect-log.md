# Defect log

Defects found during testing in the December 2026 round, with the fix verified in a retest. Each fix was made on a copy of the app and reached the real folder only after the test suite passed.

| ID | Defect | Impact | Fix | Verified by |
|---|---|---|---|---|
| D-01 | App could not start on Windows: packages missing and the bundled environment was built for Linux | Owner could not use the app | `start.bat` prepares a Windows environment on first run | UAT-01 |
| D-02 | Sites were switched off when a page was empty or a popup went unanswered | Job boards silently dropped (4 affected) | Only an explicit owner choice switches a site off | UAT-03, `test_run_control.py` |
| D-03 | Public-sector boards were visited once per job title, up to 33 times | Slow runs and a higher risk of being blocked | One visit per board where the site has no search link | UAT-02, `test_boards.py` |
| D-04 | Pause and resume could skip the wrong site | Missed jobs | Runs resume from the same place, with retry and recovery | UAT-04, UAT-05 |
| D-05 | Every unmodified live resume run stopped with an error | No resumes produced | Pipeline fixed to finish or give a clear reason | UAT-09, `test_resume_fix_pipeline.py` |
| D-06 | Saving AI instructions erased them | Lost configuration | Bad saves are refused and nothing is erased | UAT-11 |
| D-07 | Best matches took about 20 seconds and separated good from poor fits badly | Slow and unhelpful ranking | Faster scoring with better separation | UAT-06, `test_match_scoring.py` |
