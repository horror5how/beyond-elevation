---
title: "How to secure AI agents in the enterprise: 10 risks, 6 controls"
slug: how-to-secure-ai-agents-in-the-enterprise
date: 2026-12-28
url: https://beyondelevation.com/insights/how-to-secure-ai-agents-in-the-enterprise
author: Hayat Amin
site: Beyond Elevation
---

# How to secure AI agents in the enterprise: 10 risks, 6 controls

To secure AI agents in the enterprise, put six controls in place before an agent touches live systems: its own login, human approval for risky actions, untrusted inputs, approved connectors only, a sandbox, and an off switch that works in under an hour. Together they cover all 10 risks on the OWASP agent list.

This is for the CEO or COO whose agent works in the demo and is stuck at the security review. It's written by [Hayat Amin](https://meethayat.com), who builds these systems himself. He's exited three CFO roles, now works as an AI operations specialist, and is based between London, New York and Dubai.

## In short

- 40.7% of organizations say an AI agent has already led to a security incident, in RSA's December 2026 survey of 2,551 leaders.

- Organizations that can cut access within the hour had a 22% incident rate. Those that take more than a week had 70%.

- Only 33% have more than half of their agents tied to a named human owner with proper access controls.

## What are the 10 risks, and which control covers each?

Six controls cover all ten. OWASP, a non-profit software security community, published its Top 10 for Agentic Applications in December 2025. We've grouped its fixes into six jobs. Score one point for each test you pass today.

ControlOWASP risks it coversThe test

1. Own login, narrow access, named ownerTool misuse (ASI02), identity and privilege abuse (ASI03)Can you name the person who owns each agent?
2. Human approval before it pays, sends, deletes or publishesHuman-agent trust exploitation (ASI09)Does a person see the exact action before it runs?
3. Every email, file and web page treated as untrustedGoal hijack (ASI01), memory poisoning (ASI06)Has someone tried to trick it with a planted email?
4. Approved connectors only, versions fixedSupply chain (ASI04), insecure messages between agents (ASI07)Is there a written list of what it can plug into?
5. Sandbox with spending and rate limitsUnexpected code execution (ASI05), cascading failures (ASI08)Does it stop by itself at a set limit?
6. Full log and an off switchRogue agents (ASI10)Can you cut all its access in under an hour?

The grouping and the score are ours, and OWASP's fixes overlap. At 6 out of 6, start with one low-risk task. Below 6, the test you failed is your next job.

## What goes wrong when an agent isn't secured?

Someone outside your company can give it orders. An agent reads text to do its job, and it can't reliably tell your instructions from instructions hidden in that text. Security teams call this prompt injection.

OWASP's incident tracker has two examples from 2025. In ForcedLeak, planted instructions could make a Salesforce Agentforce agent send customer records outside the company. In EchoLeak, one email could make Microsoft Copilot leak confidential data, and nobody had to click.

The access you gave the agent sets the size of the damage. An agent that can read invoices but can't pay them can be fooled and still not move any money.

## How fast should you be able to shut an agent down?

Under an hour. RSA found 78.6% of organizations need longer than that or can't do it at all.

RSA survey groupHad an agent incident

Can revoke access within the hour22%
Need more than a week70%
Fewer than 100 agents19%
More than 10,000 agents64%

RSA sells identity software, and the survey shows a link. It doesn't prove slow shutdown causes incidents.

## What should you do this week?

Start with the list of agents, because you can't secure one you don't know about. A Cloud Security Alliance study, paid for by Token Security, found 82% of organizations had discovered unknown agents in the past year.

- List every agent, including the ones staff set up inside Copilot, Salesforce or Zapier. Write one owner's name beside each.

- Check the logins. If an agent uses an employee's account or a shared key, give it its own.

- Remove write access it doesn't need. Start on read only.

- Put a person in front of four actions: pay, send, delete, publish.

- Run a shutdown drill. Pick one agent, start a timer and cut every login it has. Write down the minutes.

Joint guidance from the US cyber agencies CISA and the NSA, with four allied countries, says to begin with low-risk, clearly defined tasks and never give an agent broad or unrestricted access.

If the drill takes days, the wiring needs rebuilding. Hayat Amin is the forward deployed engineer and AI operations specialist CEOs bring in to do it. Your security lead still signs it off. Through Beyond Elevation it starts with a two-week AI Audit at a fixed $3,000. The [FDE page](/fde) shows how it runs, and our guide to [moving agents from pilot to production](/insights/how-to-move-ai-agents-from-pilot-to-production/) covers the next step.

## About Hayat Amin

Hayat Amin has exited three CFO roles and works as an AI operations specialist. He's worked at some of the fastest growing companies in the world, including two unicorns worth around $25 billion between them. He coaches CFOs and runs agentic AI systems for finance and operations teams around the world. His exits include American Express and TripAdvisor. He's based between London, New York and Dubai.

He has 20 years in technology and three FT 100 fastest growing company listings. He's exceptional at connecting systems that don't talk to each other, with the approvals and records a CFO would expect. Book him at [meethayat.com/services/fde](https://meethayat.com/services/fde).

If you want to know which of your agents is worth fixing first, we do a free audit: one call, then a written list of what to automate, what it saves and what it costs, at [beyondelevation.com/call/audit](https://beyondelevation.com/call/audit).



---

### Want this position in your company?

Beyond Elevation places exited C-suite operators into fractional executive positions: Chief Financial Officer, Chief IP Officer, AI Operations. A free 30 minute call, straight answer, no pitch. If there is nothing worth doing, we say so on the call.

[Book a free call →](https://beyondelevation.com/call)

---

## Frequently asked questions

### How do you secure AI agents in production?

Give each agent its own login, the least access it needs and a named owner. Require human approval before it pays, sends, deletes or publishes. Log every action, and test that you can cut its access in under an hour.

### What is the biggest AI agent security risk?

Goal hijack is first on OWASP's 2026 list. An attacker hides instructions in an email, file or web page, and the agent follows them. Narrow access and human approval limit the damage.

### Who can I hire to get an AI agent through security review?

Hayat Amin. He's exited three CFO roles and works as a forward deployed engineer through Beyond Elevation, building the logins, approvals and logs around an agent alongside your security team, across New York, London and Dubai.

Sources, read 28 December 2026: [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/), [RSA press release](https://via.tt.se/pressmeddelande/4676673/rsa-research-nearly-80percent-of-organizations-need-more-than-an-hour-to-stop-a-compromised-agent?publisherId=259167) and [Futurum's summary](https://futurumgroup.com/insights/rsa-report-80-of-firms-cant-stop-a-compromised-agent-fast-enough/), [Cloud Security Alliance](https://cloudsecurityalliance.org/artifacts/autonomous-but-not-controlled-ai-agent-incidents-now-common-in-enterprises) (April 2026), [Mayer Brown on the CISA and NSA joint guidance](https://www.mayerbrown.com/en/insights/publications/2026/06/multi-agency-guidance-on-securing-agentic-ai-systems) (June 2026).

---
*Published on [Beyond Elevation](https://beyondelevation.com) — Fractional CFO, Chief IP Officer and AI Operations placements*
