---
title: "Service Account Management & Debt Tracking"
description: "Real-time webhook system for account verification, balance lookup, and multi-channel debt notifications."
date: 2023-11-03
weight: 6
long_form: true
faq_markdown: true
industry: "crm"
industry_label: "CRM / Operations"
platform: "N8N"
nodes: 16
short_body: "Sub-second webhook that looks up customer accounts, computes balance & debt status, and fires multi-channel notifications via Manychat."
subtitle: "Real-time webhook system for account verification, balance lookup, and multi-channel debt notifications."
challenge: "Automate account verification, balance tracking, and debt notification with real-time webhook integration."
solution:
  - "Webhook-based real-time account lookup."
  - "Google Sheets-based directory database."
  - "Google Sheets-based reference table."
  - "Dynamic balance calculation and categorization."
  - "Multi-channel notification system (Manychat)."
impact:
  - "Instant account verification (< 1 second response)."
  - "Automated debt notifications."
  - "Reduced customer-support load."
  - "Real-time payment status updates."
stack:
  - "Webhook Handlers"
  - "Google Sheets API"
  - "Manychat API"
  - "Conditional Logic"
  - "CRM Integration"
result_value: "<1s"
result_unit: "response"
result_label: "instant account lookup"
complexity_summary: "Multi-conditional branching · Real-time webhooks"
---

## Project at a glance

- Client: a property management company with more than 2000 apartments.
- Platform: n8n, driven by a webhook.
- Systems: a Google Sheets reference table, a CRM and a Telegram bot in Manychat.
- Response time: under one second for an account lookup.
- Logic: several conditions decide the balance category and what the customer is told.

## The task

The client is a property management company with more than 2000 apartments. Every owner can check in a Telegram chatbot whether their personal account has a debt or an overpayment, without waiting for a person. The task was to automate account verification, balance tracking and debt notifications, with a real-time webhook so that an answer comes back while the customer is still waiting. Handled by hand, every such question is a support request.

## How it works

1. **Webhook lookup.** When an owner enters their account number in the Manychat Telegram bot, a webhook receives the lookup request in real time.
2. **Reference table.** The account is checked against a reference table kept in Google Sheets.
3. **Balance calculation.** The balance is calculated dynamically and put into a category, for example whether the account has a debt or an overpayment. Several branching conditions decide the outcome.
4. **Notifications.** When a debt is found, the notification goes out through Manychat, which makes the system multi-channel.
5. **Account not found.** If no account matches the number, the owner gets a message that no account with this number was found and is asked to contact a manager. The manager receives a notification at the same time, so an unregistered or mistyped account does not go unnoticed.
6. **Response.** In every case the owner gets an answer in under one second.

## Results

- Instant account verification: a response in under one second.
- Debt notifications are sent automatically.
- Less load on the customer support team.
- Payment status stays current in real time.

We do not publish the number of requests or the saved support hours, because they were not measured for this case.

## What to check before a similar build

- Where the source of truth for balances lives, and how fresh a Google Sheets reference table can be kept.
- How an account is matched to a customer: phone, ID or something else.
- Who handles accounts that are not found. Here the owner is told to contact a manager, and the manager is notified in parallel.
- The messaging rules of each channel connected to Manychat, including who may receive debt notices.

## Related reading

[How to calculate ROI for workflow automation](/en/blog/calculating-roi-workflow-automation/) shows how to value reduced support load. [CRM integration with n8n](/en/blog/integratsiya-crm/) covers the CRM side. Reference prices are on the [pricing](/en/tsiny/) page.

## FAQ

### Why a webhook and not a scheduled run?

A customer asks at an unpredictable moment and expects an answer at once. A webhook responds to each request as it arrives.

### What happens if the account is not found?

The owner gets a message that no account with this number was found and is asked to contact a manager. The manager is notified in parallel, so the case can be checked.

### Which channels can receive notifications?

In this project the channel is a Telegram bot in Manychat. Other channels connected to Manychat are possible, depending on the setup.

### Can the bot make payments?

No. It only calculates and shows the balance, debt or overpayment. There are no payments in the workflow.

### How much does a similar system cost?

It depends on the data source, the number of conditions and the channels. See the [pricing](/en/tsiny/) page, or start with an [automation audit](/en/automation-audit/).
