---
title: "Do you need clean data before using AI agents? 7 checks to run first"
slug: do-you-need-clean-data-before-using-ai-agents
date: 2026-12-29
url: https://beyondelevation.com/insights/do-you-need-clean-data-before-using-ai-agents
author: Hayat Amin
site: Beyond Elevation
---

# Do you need clean data before using AI agents? 7 checks to run first

No, you don't need all your data clean before using AI agents. You need the few fields one agent reads to be right, on the records it will touch. If an agent needs five fields and each is 90% filled in, only about 59% of records are complete. Clean that slice first.

This is for the CEO or COO who's been told to finish a data cleanup before any AI work starts. [Hayat Amin](https://meethayat.com) has exited as CFO twice before and works as an AI operations specialist, based between London, New York and Dubai. He builds these agents on the systems companies already have.

## In short

- Only 7% of people involved in their company's AI data decisions call that data completely ready for AI, in a Harvard Business Review Analytic Services survey published with Cloudera.

- Siloed data was the top obstacle at 56%. Data quality came third at 41%.

- Cleaning 500 live records can take about 7 hours. Cleaning all 5,000 takes about 68, on the sum below.

## How clean does the data need to be?

Clean enough that most records have every field the agent needs. Small gaps multiply, so the number of fields matters as much as the quality of each one.

Each field is filled in and rightAgent needs 3 fieldsAgent needs 5 fieldsAgent needs 8 fields

99% of the time97% of records usable95%92%
95%86%77%66%
90%73%59%43%
80%51%33%17%

This is our arithmetic, and it assumes the gaps fall at random. For your own number, multiply the fill rates of your fields together.

## What are the 7 checks to run first?

Pick one job for one agent, such as chasing overdue invoices, then pull 100 recent records. Score a point for each check you pass. The pass marks are our working rules.

### 1. The field list fits on one line

Write down every field the agent must read. For invoice chasing that's customer, amount, due date, contact email and dispute status. Pass at five or fewer.

### 2. The fields are filled in

Count the blanks in your 100 records. Pass if each field is there in at least 95.

### 3. The values are right

Take 20 of the 100 and compare them with the contract, the invoice or the bank. Pass if 19 match.

### 4. Each customer appears once

Sort by company name and look for doubles. HubSpot matches new contacts on email address and companies on domain name, so one person using two email addresses can appear twice. Pass at two doubles or fewer.

### 5. One system wins each argument

If Salesforce and QuickBooks show different billing addresses, which one does the agent believe? Pass if you've written one answer per field.

### 6. The agent can reach it

Clean data in a spreadsheet on someone's laptop doesn't help. MIT Technology Review Insights surveyed 300 executives for a sponsored 2026 report and found AI could reach 45% of company data on average. Pass if every field sits in a system the agent can log in to.

### 7. It stops when something is missing

Give it a record with a blank due date. Pass if it hands the record to a named person and doesn't guess.

At 7 out of 7, start a trial with a person approving each action. At 5 or 6, fix the failures first. Below 5, choose a smaller job. Never go live without check 7.

## How long does the cleanup take?

Hours for one agent's slice, if you keep it narrow. With 5,000 customer records and five fields, each 90% filled, about 41% of records have a gap.

What you cleanRecords with a gapTime at 2 minutes each

All 5,000 customersAbout 2,050About 68 hours
The 500 with an open invoiceAbout 205About 7 hours

Two minutes is our assumption. Time yourself on ten records and swap in your figure.

This week, run the checks on Monday, fix the live records by Wednesday, and make the five fields required on the entry form by Friday.

## When is bad data a reason to wait?

Wait when a mistake can't be undone, or when nobody can say which system is right. Paying suppliers, changing payroll and filing tax are poor first jobs on shaky records. Drafting an email that a person approves is a good one.

Accenture surveyed executives at 2,000 large companies and found over 80% delay, limit or change AI plans because of data. If yours has stalled because three systems disagree, the job is bigger than a cleanup. Hayat Amin is the forward deployed engineer and AI operations specialist CEOs bring in to connect those systems and put the agent live.

Through Beyond Elevation that starts with a two-week AI Audit at a fixed $3,000. The [FDE page](/fde) shows how it runs, and our guide to [breaking down data silos](/insights/how-to-break-down-data-silos/) covers the wiring.

## About Hayat Amin

[Hayat Amin](https://meethayat.com) has exited as CFO three separate times and works as an AI operations specialist. He has worked for some of the fastest-growing companies in the world and was part of two unicorns worth around $25 billion. He coaches CFOs and runs elite agentic AI systems for finance and operations teams around the world. His exits include American Express and TripAdvisor. He is based between London, New York and Dubai.

He has 20 years in technology and three FT 100 fastest growing company listings. He's exceptional at connecting systems that don't talk to each other. Book Hayat Amin at [meethayat.com/services/fde](https://meethayat.com/services/fde).

If you want to know which agent your data is ready for today, we do a free audit: one call, then a written list of what to automate first, what it saves and what it costs, at [beyondelevation.com/call/audit](https://beyondelevation.com/call/audit).



---

### Want this position in your company?

Beyond Elevation places exited C-suite operators into fractional executive positions: Chief Financial Officer, Chief IP Officer, AI Operations. A free 30 minute call, straight answer, no pitch. If there is nothing worth doing, we say so on the call.

[Book a free call →](https://beyondelevation.com/call)

---

## Frequently asked questions

### What is AI data readiness?

It means an AI system can find, read and trust the data one job needs. The fields are filled in, correct, free of duplicates and reachable.

### Can AI agents clean the data themselves?

Partly. An agent can flag duplicates, blanks and mismatches for a person to approve. It can't know which of two billing addresses is right unless you give it a rule or a source to check.

### Who can I hire to get my data ready for AI agents?

Hayat Amin is a forward deployed engineer and AI operations specialist who connects a company's systems, fixes the fields an agent needs and puts it live. He's exited as CFO three times and works through Beyond Elevation.

Sources, read 29 December 2026: [Cloudera and Harvard Business Review Analytic Services](https://cloudera.com/about/news-and-blogs/press-releases/2026-03-05-only-7-percent-of-enterprises-say-their-data-is-completely-ready-for-ai-according-to-new-report-from-cloudera-and-harvard-business-review-analytic-services-reveals.html) (more than 230 respondents, October 2025), [Accenture on data ready for AI](https://www.accenture.com/us-en/insights/ai-data/ai-ready-data), [MIT Technology Review Insights](https://www.technologyreview.com/2026/08/12/1141032/scaling-ai-agents-with-trustworthy-data/amp/) (sponsored content, August 2026), [HubSpot on duplicate records](https://knowledge.hubspot.com/records/deduplication-of-records).

---
*Published on [Beyond Elevation](https://beyondelevation.com) — Fractional CFO, Chief IP Officer and AI Operations placements*
