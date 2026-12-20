---
title: "E-Commerce Order Recovery & Data Mining"
description: "Single-run workflow that recovered 5+ years of historical orders and populated a full product catalogue."
date: 2023-08-14
weight: 4
long_form: true
faq_markdown: true
industry: "ecommerce"
industry_label: "E-commerce"
platform: "N8N"
nodes: 12
short_body: "5 years of historical orders unlocked from an e-commerce backend, deduplicated and loaded into a clean Sheets catalogue ready for BI."
subtitle: "Single-run workflow that recovered 5+ years of historical orders and populated a full product catalogue."
challenge: "Recover historical order data, extract detailed product information, and populate a database for business intelligence."
solution:
  - "Paginated API calls retrieving 500+ historical records."
  - "Deep data extraction of nested product details."
  - "Intelligent product grouping and deduplication."
  - "Batch update with conflict resolution."
impact:
  - "Recovered 5+ years of historical order data."
  - "Populated database with 1000+ products."
  - "Enabled business intelligence and analytics."
  - "Single-run recovery operation."
stack:
  - "E-commerce API"
  - "Google Sheets API"
  - "JavaScript"
  - "Pagination"
  - "Data Transformation"
result_value: "1000+"
result_unit: "products"
result_label: "recovered & catalogued"
complexity_summary: "Complex nested extraction · Advanced transformation"
---

## Project at a glance

- Platform: n8n, 12 nodes.
- Systems: KeyCRM (via its API) and Google Sheets.
- Scale: the store's flow in KeyCRM is about 150-200 orders a day on average.
- Type: a single-run recovery workflow, not a scheduled sync.
- Output: a clean product catalogue built from historical orders.

## The task

The store's orders live in KeyCRM, which held more than five years of order history, but the data was not usable for analysis. Product details sat inside the orders, one order at a time. To get a catalogue, every order had to be opened, its products read out and the repeats merged. The goal was to recover the history, extract the product information and fill a database that business intelligence could work with.

## How it works

1. **Paginated API calls.** The workflow requests historical records page by page and retrieves 500+ of them, instead of asking for everything in one call.
2. **Deep extraction.** Product details are nested inside each order, so the workflow reads them out of the nested structure of every record.
3. **Grouping and deduplication.** The same product appears in many orders. Entries are grouped so each product lands in the catalogue once.
4. **Batch update with conflict resolution.** The results are written to Google Sheets in batches. When the same product comes up more than once with different values, a conflict rule decides what is kept.

It was built to run once as a recovery operation. Ongoing sync between a shop and a sheet is a separate kind of workflow.

## Results

- More than five years of historical order data recovered.
- A database filled with 1000+ products.
- Data ready for business intelligence and analytics.
- The whole recovery done in a single run.

## What to check before a similar recovery

- API limits: how many records per page and how many requests per minute are allowed.
- The product key: SKU, ID or name. Grouping is only as good as the key.
- Data quality in old orders: renamed, deleted or merged products.
- Where the result should live, and who owns it afterwards.

## Related reading

[How to calculate ROI for workflow automation](/en/blog/calculating-roi-workflow-automation/) shows how to value recovered data. Another KeyCRM project is the [SadiControl to KeyCRM sync](/en/portfolio/sadicontrol-keycrm-sync/). For other store workflows, see [e-commerce automation in 2026](/en/blog/ecommerce-automation-2026/) and the [pricing](/en/tsiny/) page.

## FAQ

### Why was it a single run?

The task was to recover history once and build a catalogue from it. After that, new orders are a different problem and need a sync rather than a recovery.

### Does the catalogue update automatically afterwards?

Not in this project. The workflow recovered historical data. Keeping the catalogue current would be a separate workflow.

### What if the KeyCRM API has strict limits?

Pagination and batch writes exist for this reason: the workflow takes data in portions. Limits still have to be checked for each store before the build.

### How much does a similar project cost?

It depends on the API, the amount of history and how messy the product data is. The [pricing](/en/tsiny/) page gives reference points, and an [automation audit](/en/automation-audit/) helps when the scope is unclear.
