## Fault 1: Unsorted down-device list in linkwatch.py

Symptom: The down-device list was not alphabetically sorted.

Cause: The summarize() function collected down-device names without sorting them.

Fix: Used sorted() to alphabetically sort the down-device list.

Prevent: Add tests that verify down-device names are returned in alphabetical order.

## Fault 2: Incorrect uptime calculation in linkwatch.py

Symptom: The summary displayed an incorrect uptime percentage.

Cause: The summarize() function passed the total device count before the up-device count to uptime_percent().

Fix: Corrected the argument order to pass the up-device count first and the total device count second.

Prevent: Add tests that verify uptime percentages using known device counts.

## Fault 3: Jenkins ignored test failures

Symptom: The Jenkins pipeline could report success even when pytest tests failed.

Cause: The Test stage used `|| true`, which forced the shell command to return success regardless of pytest's result.

Fix: Removed `|| true` from the pytest command so Jenkins detects test failures.

Prevent: Ensure CI pipelines preserve test exit codes so failed tests cause the pipeline to fail.

## Fault 4: Missing repository checkout in GitHub Actions

Symptom: The test job could not access the repository files needed to run pytest.

Cause: The test job did not include an actions/checkout step. Each GitHub Actions job runs on a separate runner and starts without the repository files.

Fix: Added actions/checkout@v5 before the Python setup step in the test job.

Prevent: Ensure every job that needs repository files checks out the code before running commands.

## Fault 5: Dockerfile uses SEED before declaring it

Symptom: The Docker image could have an empty or incorrect seed label.

Cause: The LABEL instruction referenced $SEED before the ARG instruction declared it.

Fix: Moved ARG SEED=11 above the LABEL instruction.

Prevent: Declare Docker build arguments before using them in instructions.

## Fault 6: Invalid ports format in compose.yaml

Symptom: Docker Compose could not correctly validate the port mapping.

Cause: The ports property was defined as a string instead of a YAML list.

Fix: Changed the ports property to a list containing the 8811:8811 mapping.

Prevent: Validate Compose files with docker compose config before deployment.

## Fault 7: Incorrect creates path in Ansible playbook

Symptom: Ansible could repeatedly execute the linkwatch startup command.

Cause: The creates option checked /tmp/linkwatch.out, but the command created linkwatch.out inside /opt/linkwatch.

Fix: Changed the creates path to /opt/linkwatch/linkwatch.out.

Prevent: Ensure Ansible creates checks match the actual file paths used by commands.

## Fault 8: Unnecessary log file read in server.py

Symptom: The /health endpoint failed when the log file was missing.

Cause: The do_GET() method opened the log file for every HTTP request, including requests that did not need it.

Fix: Changed do_GET() to read the log file only when the requested path is /summary.

Prevent: Test HTTP endpoints independently, including when required data files are unavailable.

## Optional

R1: The Nagios Seed service check expected seed 18 instead of 11. Fixed it by changing the expected value to 11 in optional/bytown.cfg.
R2: Event 65 in optional/events.ndjson used single quotes, making the line invalid JSON. Fixed it by replacing the single quotes with double quotes.
