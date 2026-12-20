---
title: "Automated File-Based Data Synchronization"
description: "File-based data synchronization: a dual-trigger workflow that parses Excel uploads from Google Drive into a normalized Google Sheets database."
date: 2023-12-01
weight: 8
long_form: true
faq_markdown: true
industry: "operations"
industry_label: "Operations / Data"
platform: "N8N"
nodes: 7
short_body: "Drop an Excel file into a shared Drive folder - within seconds it's parsed, normalized, and merged into the central Sheets database."
subtitle: "Dual-trigger ingest that parses Excel uploads from Google Drive into a normalized Sheets database."
challenge: "Synchronize debt data from Excel files uploaded to Google Drive into a central Google Sheets database with normalization."
solution:
  - "Dual triggers: scheduled sync + file-upload detection."
  - "Automatic file download from Google Drive."
  - "Excel file parsing and data extraction."
  - "Data normalization with format conversion."
impact:
  - "Eliminated manual file-import process."
  - "Real-time data synchronization."
  - "Reduced data-entry errors."
  - "Complete file-history tracking."
  - "Supports daily syncs + on-demand uploads."
stack:
  - "Google Drive API"
  - "Excel Parsing"
  - "Google Sheets API"
  - "JavaScript"
  - "Error Handling"
result_value: "0"
result_unit: "manual imports"
result_label: "fully automated ingest"
complexity_summary: "Dual-trigger architecture · File processing"
---

## Project at a glance

- Platform: n8n, 7 nodes.
- Systems: Google Drive (incoming Excel files) and Google Sheets (central database).
- Data: debt and overpayment per account, delivered as Excel files by an accountant.
- Triggers: a daily schedule and detection of a newly uploaded file.

## The task

An accountant uploads several Excel files with debt data to a Google Drive folder, and the files show which account owes money and which has overpaid. The business needed all of it in one central Google Sheets database, in one consistent format. Importing by hand meant opening each file, copying rows, fixing formats and hoping nothing was skipped. The goal was to remove that step and keep the central sheet in sync with whatever lands in the folder, so that nobody has to read the files to see who has a debt or an overpayment.

## How it works

The workflow is short, but it has two entry points that lead into the same processing chain:

1. A scheduled trigger runs the sync every day.
2. A file-upload trigger fires when a new file appears in the Drive folder, so an on-demand upload does not wait for the next scheduled run.
3. The workflow downloads the file from Google Drive.
4. It parses the Excel file and extracts the rows.
5. It normalizes the data: values are converted to the formats the central sheet expects.
6. It merges the result into the Google Sheets database.

The stack also includes error handling for the file and sheet steps. The schedule covers the regular daily sync, and the upload trigger covers files that arrive between runs.

## Results

- The manual file import is gone: the case metric is 0 manual imports.
- Data goes from the file to the central sheet without retyping, so there are fewer data-entry errors.
- The debt or overpayment of each account is read from the files automatically.
- The history of processed files is kept.
- Both modes work: a daily sync and on-demand uploads.

We do not publish volumes or time savings for this case, because they were not measured.

## What to check before building a similar sync

- Is the file layout stable? Parsing depends on the same columns and header row every time.
- Which column identifies a record, so that a repeated file updates data instead of duplicating it?
- Who uploads the files, and who has access to the folder? Here it is an accountant, who only has to drop the files into the folder.
- What counts as a bad file, and who should be told about it?

## Related reading

[How to calculate ROI for workflow automation](/en/blog/calculating-roi-workflow-automation/) helps you estimate the data-entry time you would save. [Getting started with self-hosted n8n](/en/blog/start-with-self-hosted-n8n/) explains the platform behind this workflow. See also the [pricing](/en/tsiny/) page.

## FAQ

### Which file formats does it handle?

In this project the workflow parses Excel files. Other formats, such as CSV, need their own parsing step, which we would define at the start of a project.

### Does it work in real time?

There are two modes: a daily scheduled run, and processing of a file when it is uploaded. Both end in the same Google Sheets database.

### Can the data go somewhere other than Google Sheets?

Here the target is Google Sheets. Another target is possible if it has an API, and the scope depends on the system.

### How much does a similar integration cost?

It depends on how many file layouts there are and how complex the normalization rules are. The [pricing](/en/tsiny/) page gives reference points, and an [automation audit](/en/automation-audit/) helps when the scope is unclear.
