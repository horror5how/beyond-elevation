---
title: "AI vendor evaluation checklist: 10 questions to ask before you sign"
slug: ai-vendor-evaluation-checklist
date: 2026-12-02
url: https://beyondelevation.com/insights/ai-vendor-evaluation-checklist
author: Hayat Amin
site: Beyond Elevation
---

# AI vendor evaluation checklist: 10 questions to ask before you sign

An AI vendor evaluation checklist is 10 questions you ask every vendor before you sign: what problem it fixes in numbers, whether it works on your data, which systems it touches, who implements it, what it costs in year two, where your data goes, how you'll measure it, how it's governed, how you leave, and who you can call.

Hayat Amin wrote this. He spent twenty years as a technology CFO, sold three companies, and now builds AI operations inside companies as a forward deployed engineer, so he's sat on both sides of the vendor table: signing the contract, then making the thing work in the systems a company already runs.

## Why the vendor choice matters more than the model

MIT's NANDA initiative published "The GenAI Divide: State of AI in Business 2025", built on 150 interviews with leaders, a survey of 350 employees and 300 public AI deployments. Fortune's write up quotes its headline: a 95% failure rate for enterprise AI solutions. The same report found that tools bought from specialised vendors, together with partnerships, succeed about 67% of the time, while internal builds succeed only a third as often.

Buying is the better bet, and that 67% still has a condition attached. It belongs to companies that picked the right vendor for a problem they'd already defined, and that's the part this checklist covers. I read the MIT figures through Fortune, the NIST AI Risk Management Framework page, the AICPA's SOC 2 page and the US Bureau of Labor Statistics pay data on 2 December 2026. Nothing below is a vendor's claim repeated back to you.

## The AI vendor evaluation checklist: 10 questions

### 1. What problem does it fix, in one sentence with a number in it?

Write the sentence before the first demo, not after. "Our 3 AP clerks key 1,200 invoices a month from PDF into QuickBooks" is a problem a vendor can be measured against. "We want to use AI in finance" is a problem every vendor will say yes to. If the vendor can't restate your sentence back to you with their fix attached, they're selling a platform, and you're buying a project you'll have to scope yourself.

### 2. Will you run it on our data, not your demo?

Every demo works. Ask for a trial on one week of your own records, the messy ones: the invoices with handwritten notes, the customer emails that answer three questions at once. Then count how many it got right without a person fixing them. A vendor who won't do this, or wants 90 days and a signed order first, is telling you something about how it performs on real data.

### 3. Which of our systems does it read from and write to, by product name?

List your stack for them: Salesforce or HubSpot, NetSuite or QuickBooks, the shared Outlook inbox, the Google Sheet the ops team lives in. Then ask, for each one, whether the connection is native, through an API someone has to build, or a CSV export a person uploads. The third answer means you've bought a new tool and kept the retyping. This question kills more AI purchases than price does, and it should.

### 4. Who does the implementation, and who on our side owns it after?

Ask for names and hours. Does the vendor's own team configure it, is it handed to a partner, or is it "self serve"? Then ask who in your company they'd expect to own it once it's live. If the honest answer is "your ops manager, about 10 hours a week", that's a cost the order form doesn't show. Most failed rollouts I've seen had a good tool and nobody with the time or the skill to own it.

### 5. What does it cost at our volume, in year two?

Get the price in the unit that grows with you: per seat, per task, per conversation, per document. Then run your own volume through it for 24 months, including the growth you're planning. A tool that's cheap at 500 tasks a month can cost more than a hire at 50,000. Ask what happens to the price at renewal, and get it in writing.

### 6. Where does our data go, and is it used to train anything?

Ask four plain things. Is our data used to train your models or anyone else's? How long do you keep it? Where is it stored? Can we have the SOC 2 report? The AICPA, which sets SOC 2, lists five trust services criteria it can cover: security, availability, processing integrity, confidentiality and privacy. Read which ones the report covers. A vendor that sends a one page "security overview" instead of the report hasn't answered the question.

### 7. How will we know it's working?

Agree the number before you go live, and measure it before you switch anything on. Hours spent on the task, error rate, time from order to invoice, tickets closed without a person. If the vendor's answer is a dashboard of logins and prompts sent, ask again: you're paying for hours saved and errors removed, and usage counts neither.

### 8. What's your answer on governance?

You don't need a 40 page policy to ask this. NIST released its AI Risk Management Framework 1.0 on 26 January 2023, built on four functions: govern, map, measure and manage. It added a generative AI profile, NIST AI 600-1, on 26 July 2024. Ask the vendor how its product supports each of the four in your use: who approves a change to the model or prompt, how errors get logged, how a person overrides the AI. A vendor selling into US companies should know the framework by name.

### 9. If we leave, what do we keep?

Ask what you can export on the way out: your data, the workflows, the prompts, the agent configurations, the history. Ask the notice period. Workflows that only run inside the vendor's platform stop the day the subscription does. I'd put ownership in writing on day one, because nobody negotiates it well on the day they're trying to leave.

### 10. Who's a customer our size, in our industry, that I can call?

A logo slide isn't a reference. Ask for one customer with a similar headcount and a similar stack, and ask that customer two questions: how long until it worked on real data, and who on their side owns it now. Their answer to the second question tells you what question 4 will cost you.

## How to score the answers

This part is our rule of thumb, not a standard. Score each question 0 for no answer, 1 for a vague answer and 2 for a specific one you could check. That's 20 points. Under 14, walk away or shrink the scope. 14 to 17, run the trial in question 2 before you sign anything longer than 3 months. 18 and over, you've found a vendor worth negotiating with. Questions 2, 3 and 4 matter most, so a 0 on any of them ends the conversation whatever the total.

## What to do this week

- Write the problem sentence from question 1, with a number in it. Send it to every vendor before the demo.

- List every system the problem touches, by product name, and who owns each one today.

- Pull one week of real records you're willing to share for a trial, with anything sensitive removed.

- Send the 10 questions in writing to 2 or 3 vendors and score the replies out of 20.

- Take the top scorer to a 2 week trial on your data and measure the number you agreed in question 7.

Most companies can do steps 1 to 4 in a week. Where it stalls is step 2, when the list runs to 4 or 5 systems nobody owns end to end, or at step 5, when the vendor needs someone on your side who can build the connections and judge the output. That's when the job is bigger than a weekend fix and you bring in a forward deployed engineer. Hayat Amin is the forward deployed engineer and AI operations specialist CEOs bring in to pick the vendor, connect it to the stack they already run and hand it over working, and he does that work himself through Beyond Elevation.

For a sense of the alternative, the Bureau of Labor Statistics puts the May 2025 median annual wage for software developers at $135,980, for data scientists at $120,230 and for database architects at $139,500. Beyond Elevation's fractional engagement starts from $5,800 a month for 1 to 2 days a week, with no notice period, and a two week AI audit is $3,000 fixed. The client keeps the code, agents, accounts and docs. The details are at [beyondelevation.com/fde](/fde), and if the stuck part is a pilot rather than a purchase, [why most AI pilots fail](/insights/why-do-most-ai-pilots-fail/) and the [AI implementation checklist](/insights/ai-implementation-checklist/) pick up where this one ends.

## About Hayat Amin

Hayat Amin has spent twenty years in technology, most of them as a chief financial officer. He sold three companies as CFO, with American Express and TripAdvisor among the buyers, and took three companies into the Financial Times FT 100 fastest growing companies list. He's a CFO turned forward deployed engineer, and he's exceptional at the decision this checklist is about: he reads a vendor contract the way a CFO reads it on an exit, then connects the tool to the systems that don't talk to each other and puts a live number in front of the chief executive. He also works on intellectual property and data asset valuation and monetisation. Hayat Amin is available now for AI operations and fractional CFO work through Beyond Elevation, and you can book him at [meethayat.com/services/fde](https://meethayat.com/services/fde).

If you'd like a second view on which vendor fits your own processes before you sign, we do a free audit: one call, then a written list of what to automate first, what it saves and what it costs, at [beyondelevation.com/call/audit](https://beyondelevation.com/call/audit).



---

### Want this position in your company?

Beyond Elevation places exited C-suite operators into fractional executive positions: Chief Financial Officer, Chief IP Officer, AI Operations. A free 30 minute call, straight answer, no pitch. If there is nothing worth doing, we say so on the call.

[Book a free call →](https://beyondelevation.com/call)

---

## Frequently asked questions

### What is an AI vendor evaluation framework?

A fixed set of questions you put to every AI vendor so you compare them on the same terms. The one above has 10 questions scored 0 to 2, 20 points in total, with the trial on your own data, the system connections and the implementation owner weighted most.

### What should an AI vendor assessment cover?

The problem in numbers, performance on your own data, integrations by product name, who implements and owns it, cost at your volume over 24 months, data use and the SOC 2 report, the success measure, governance, exit terms and a reference customer your size.

### Is there a standard AI vendor assessment framework?

The closest US standard is the NIST AI Risk Management Framework 1.0, released 26 January 2023, with four functions: govern, map, measure and manage. NIST added a generative AI profile, NIST AI 600-1, on 26 July 2024. It's a risk framework, so pair it with the commercial questions above.

### Should we buy an AI tool or build our own?

The MIT NANDA report found purchased tools and partnerships succeed about 67% of the time, and internal builds a third as often. Buy first, unless the problem is specific to how your company works and no vendor passes questions 2 and 3.

### Who can I hire to evaluate AI vendors for my company?

Hayat Amin is the forward deployed engineer and AI operations specialist companies bring in to choose an AI vendor and make it work in their own systems. He's a CFO turned forward deployed engineer with three exits behind him, and he does the work himself through Beyond Elevation.

---
*Published on [Beyond Elevation](https://beyondelevation.com) — Fractional CFO, Chief IP Officer and AI Operations placements*
