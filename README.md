# Placement Notice Organizer
Track 1 · Autopilot

A placement coordinator can drop a UTF-8 text notice into a folder and get an Excel-readable tracker entry or a review decision. The prototype handles English notices with explicit ISO application dates (YYYY-MM-DD).

## Start in VS Code on Windows
1. Extract the ZIP. Open the folder containing organizer.py. Use Terminal → New Terminal.
2. Check Python with `py --version` (3.9 or later). If your system uses `python` or `python3`, substitute that command below.
3. Install and open Ollama from https://ollama.com/download if needed. Run `ollama pull qwen2.5:1.5b` once. Allow time and disk space for this download. If Ollama is installed with another model, use `ollama list` and set `$env:PLACEMENT_MODEL="your-installed-model"` in PowerShell.
4. Run `py organizer.py --samples`. The watcher keeps running. Open work/placements.csv in VS Code and work/actions.log. Press Ctrl+C to stop. For a single pass use `py organizer.py --samples --once`. If the server is offline, start Ollama and retry. Close the CSV in Excel if Windows locks it.

## Design and safety
The watcher reads text, calls a local model for structured extraction, and validates each field against the source. Python controls every write. The model has no tools, shell or network access through the app. SQLite remembers content hashes and decisions. The CSV is regenerated from committed rows, so retrying an identical file after a failure cannot add a second tracker entry. Invalid or incomplete fields send the original notice to review. A transient model failure leaves the input pending. Reviewers can correct a notice and copy the edited text back into the inbox. Use one watcher per project folder.

Use fictional notices for the demo. Literal matching catches unsupported text but cannot prove that a real date in a notice is the correct application date. Inspect the second sample to verify which date the model chose. Date formats outside the supported scope go to review.

## Live demo / recording (under three minutes)
- Show the three fictional notices. Point out the interview date in the second and the missing closing date in the third.
- Start the watcher with samples. Expected tracker rows are Blue Finch Analytics / Data Analyst Intern / 2027-01-15 and Maple Circuit Labs / Technical Support Trainee / 2027-01-22.
- Show the third notice in work/review and its reason in work/actions.log.
- Copy the first sample into work/inbox again. Show the duplicate log entry and unchanged tracker row count.
- Record the actual results and elapsed time from your run in your submission. Sample expectations are not measured results.

## Submission and credits
Create your repository during the event, commit your working stages, record the actual run, and keep the local demo ready. Include the problem, design, safety controls and observed results in your write-up. Credits: Python standard library (including sqlite3), SQLite, Ollama and Qwen2.5 by the Qwen team. Disclose AI coding assistance as required by the event.

## Live test results

I ran the organizer on three fictional placement notices using a local Qwen2.5 model. It added two valid notices to the CSV tracker. For Maple Circuit Labs, it selected the January 22 application deadline from a notice that also mentioned a February 3 interview. It routed the third notice to review because the deadline was missing.

I submitted the first notice again. The organizer logged “Already recorded,” and the tracker stayed at two rows.
## Live test results

I tested three fictional placement notices using a local Qwen2.5 model.

- Blue Finch Analytics was added to the tracker with the correct deadline of 2027-01-15.
- For Maple Circuit Labs, the organizer selected the application deadline of 2027-01-22 from a notice that also mentioned an interview on 2027-02-03.
- The third notice went to review because its application deadline was missing.
- When I submitted the first notice again, the organizer logged "Already recorded" and the tracker stayed at two rows.
