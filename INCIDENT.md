## Fault 1: Incorrect summary output in linkwatch.py

Symptom: The down-device list was not alphabetically sorted, and uptime percentages were incorrect.

Cause: The summarize() function did not sort down-device names and passed the total device count before the up-device count to uptime_percent().

Fix: Used sorted() to sort down-device names and corrected the uptime_percent() argument order.

Prevent: Add tests that check alphabetical ordering and verify uptime percentages using known device counts.

## Fault 2: Jenkins ignored test failures

Symptom: The Jenkins pipeline could report success even when pytest tests failed.

Cause: The Test stage used `|| true`, which forced the shell command to return success regardless of pytest's result.

Fix: Removed `|| true` from the pytest command so Jenkins detects test failures.

Prevent: Ensure CI pipelines preserve test exit codes so failed tests cause the pipeline to fail.

## Fault 3: Missing repository checkout in GitHub Actions

Symptom: The test job could not access the repository files needed to run pytest.

**Cause: The test job did not include an actions/checkout step. Each GitHub Actions job runs on a separate runner and starts without the repository files.

Fix: Added actions/checkout@v5 before the Python setup step in the test job.

Prevent: Ensure every job that needs repository files checks out the code before running commands.
