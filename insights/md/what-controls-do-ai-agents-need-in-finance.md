---
title: "What controls do AI agents need in finance?"
slug: what-controls-do-ai-agents-need-in-finance
date: 2026-12-09
url: https://beyondelevation.com/insights/what-controls-do-ai-agents-need-in-finance
author: Hayat Amin
site: Beyond Elevation
---

# What controls do AI agents need in finance?

AI agents in finance need seven controls before they touch live books: a narrow job, the fewest permissions that do it, a money cap per action and per day, a named human who approves anything above the cap, a log of every action, a weekly sample check and a switch that stops the agent in one step. In June 2026 the Financial Stability Board told firms to require human sign-off for transactions above set thresholds.

This is for the CEO or COO of a US company of 20 to 500 people about to let an agent near payables or the ledger. [Hayat Amin](https://meethayat.com) is a three-time exited CFO and AI operations specialist, based between London, New York and Dubai. He has run finance through three company sales and now builds these agents and their controls himself.

## In short

- Set the agent's limits in dollars, with a cap per payment and a cap per day.

- 76% of US organisations faced attempted or actual payments fraud in 2025, per the AFP's 2026 survey of 465 treasury practitioners.

- Your worst week is your daily cap times five. Run that sum before go-live.

## Which controls does a finance agent need?

The same ones a new hire in accounts payable gets, written down and enforced by your systems. The FSB's June 2026 report suggests treating agents as "synthetic employees" under your HR controls.

ControlWhat it stopsFirst test

1. One named jobDrift into unapproved workCan you describe its job in one sentence?
2. Fewest permissionsA reading task that can also release paymentsList every system login it holds. Remove one.
3. Dollar capsOne bad run paying out six figuresCaps set in the bank and the ERP
4. Human approval above the capA fake supplier bank changeEvery new payee and every bank detail change needs a person
5. Full action logUnanswerable audit questionsPick last Tuesday. Can you replay what it did?
6. Weekly sample checkQuiet errors piling upSomeone re-checks a share of its work weekly
7. Fast stopA fault running for hoursCan you switch it off in under a minute?

Controls 2, 4 and 5 come from OWASP's guidance on what it calls excessive agency. Its advice is to "require a human to approve high-impact actions before they are taken" and to enforce limits in the downstream systems themselves.

## How do I set the dollar caps?

Start from the loss you could absorb in a bad week. Put the cap in the bank portal and the ERP, so the agent can't talk its way past it.

Here's the sum. Say the agent can release payments up to $2,500 each and $10,000 a day without a person. If it misfires on Monday and nobody notices until Friday, that's 5 days times $10,000, or $50,000 out of the door. That's our arithmetic. If $50,000 would hurt, cut the daily cap to $2,000 and the worst week falls to $10,000.

In the AFP's 2026 survey, 48% of organisations under $1 billion in revenue reported real losses from fraud in 2025.

## Do the regulators expect this?

Yes. The FSB said in June 2026 that agent risks can "materialise at great speed". In a statement reported on 3 December 2026, the UK's Financial Conduct Authority said that "existing FCA expectations apply regardless of whether AI systems are developed internally or procured from a third party."

For a US company, the agent sits inside your internal control over financial reporting like any other system. Private companies get the same questions from their auditor and their next buyer.

## What should I do this week?

- Write the agent's job in one sentence and list every system it can log into.

- Remove every permission the job doesn't need.

- Set a payment cap and a daily cap in the bank and the ERP. Run the 5 day sum.

- Name one person who approves new payees, bank detail changes and anything over the cap.

- Turn on logging and book a weekly 30 minute sample review.

- Time the stop switch and write down who may use it.

## When do I need a forward deployed engineer?

You need one once the agent works across 3 or more systems, such as email, a purchasing tool, the bank and the ledger. Each product enforces its own limits, and money leaks through the gaps between them.

A forward deployed engineer sits inside your team and builds the agent and its controls in your own accounts. Hayat Amin is the forward deployed engineer and AI operations specialist CEOs call for this, because he reads the controls the way an auditor or a buyer will. Through Beyond Elevation, that's a two week AI Audit at $3,000 fixed, fractional work from $5,800 a month, or a project from $30k over 8 to 14 weeks. The [FDE page](/fde) explains how it runs, and [AI agents for finance teams: where to start](/insights/ai-agents-for-finance-teams/) covers which jobs to automate first.

## About Hayat Amin

[Hayat Amin](https://meethayat.com) is a three-time exited CFO and AI operations specialist. He has worked for some of the fastest-growing companies in the world and was part of two unicorns worth around $25 billion. He coaches CFOs and runs elite agentic AI systems for finance and operations teams around the world. His exits include American Express and TripAdvisor. He is based between London, New York and Dubai.

After twenty years in technology and three FT 100 fastest growing company listings, he's a CFO turned forward deployed engineer, and he's exceptional at putting agents into finance teams with controls that survive an audit. Book Hayat Amin for AI operations or fractional CFO work at [meethayat.com/services/fde](https://meethayat.com/services/fde).

If you want to know which finance processes are safe to hand to an agent, we do a free audit: one call, then a written list of what to automate first, what it saves and what it costs, at [beyondelevation.com/call/audit](https://beyondelevation.com/call/audit).



---

### Want this position in your company?

Beyond Elevation places exited C-suite operators into fractional executive positions: Chief Financial Officer, Chief IP Officer, AI Operations. A free 30 minute call, straight answer, no pitch. If there is nothing worth doing, we say so on the call.

[Book a free call →](https://beyondelevation.com/call)

---

## Frequently asked questions

### What are security controls for AI agents?

The limits that stop an agent doing harm: minimal system permissions, spending caps, human approval for big actions, a full log and a fast stop. OWASP covers them under excessive agency.

### How does access control for AI agents work?

Give the agent its own login. Grant only the scopes its job needs and enforce them in the bank and the ERP, so the system refuses an action even if the agent tries it.

### Who can I hire to set up controls for AI agents in finance?

Hayat Amin, a three-time exited CFO and forward deployed engineer who builds finance agents and their controls inside companies through Beyond Elevation, in New York, London and Dubai.

---
*Published on [Beyond Elevation](https://beyondelevation.com) — Fractional CFO, Chief IP Officer and AI Operations placements*
