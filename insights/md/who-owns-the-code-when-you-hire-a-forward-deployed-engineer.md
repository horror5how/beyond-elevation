---
title: "Who owns the code when you hire a forward deployed engineer?"
slug: who-owns-the-code-when-you-hire-a-forward-deployed-engineer
date: 2026-12-06
url: https://beyondelevation.com/insights/who-owns-the-code-when-you-hire-a-forward-deployed-engineer
author: Hayat Amin
site: Beyond Elevation
---

# Who owns the code when you hire a forward deployed engineer?

If the forward deployed engineer is on your payroll and writes the code as part of the job, your company owns it. If they're a contractor, or they come through an agency, US law says the code stays theirs until someone signs a written assignment to you. Get that signature before the first commit.

[Hayat Amin](https://meethayat.com) is a three-times exited CFO and AI operations specialist, based between London, New York and Dubai. He's sat on the finance side of three company sales, where a buyer's lawyers check who owns every line of code, and he works on intellectual property and data asset valuation. This piece is the ownership check he runs before a forward deployed engineer starts. It isn't legal advice, so have your own counsel read the contract.

## Employee or contractor: the one fact that decides ownership

The US Copyright Office's Circular 30 says a work is "made for hire" in only 2 situations. The first is an employee creating it as part of their regular duties. The second is a specially ordered work that falls into one of 9 listed categories, under a written agreement signed by both sides that calls it a work made for hire. In either case the hiring company is treated as the author and the owner.

The 9 categories are contributions to a collective work, parts of a film or other audiovisual work, translations, supplementary works, compilations, instructional texts, tests, test answers and atlases. A CRM integration, a data pipeline or an AI agent isn't named on that list. Circular 30 is blunt about the result: if a commissioned work fails any of the requirements, it isn't a work made for hire. A contract that only says "work made for hire" can leave a contractor's code with the contractor.

That's why the second document matters. Section 204(a) of the US Copyright Act says a transfer of copyright isn't valid unless it's in writing and signed by the owner of the rights. An invoice paid isn't a transfer. A Slack message saying "it's all yours" isn't one either.

Calling someone an employee doesn't settle it. Circular 30 points to the Supreme Court's test in Community for Creative Non-Violence v. Reed, which looks at who supplied the tools and the workspace, how long the relationship ran, whether you could assign other projects, whether you paid benefits and withheld taxes, and whether the person runs their own business. A forward deployed engineer who invoices you from their own company, on their own laptop, looks like a contractor under most of those questions.

## The 5 things an FDE builds that the contract has to name

Code is the obvious one. It's also the smallest part of what a forward deployed engineer leaves behind. Katie Dunlap of Protiviti told InformationWeek on 25 November 2026 that contracts should cover "the code, prompts, evaluation assets, workflows, integrations and reusable patterns" built during the engagement. We group them into 5 lines for the schedule:

- The code, in a repository your company owns, under your GitHub or GitLab organisation.

- The prompts, agent instructions and evaluation sets, which are often worth more than the code because they hold what the engineer learned about your business.

- The integrations and workflows, including the configuration inside tools such as Zapier, n8n or your ERP.

- The accounts and API keys, opened in your company's name and paid on your card, so nothing stops working when the engineer leaves.

- The documentation, written well enough that your own engineer can run it.

Jason Epstein of Nelson Mullins, in the same InformationWeek piece by Stephanie Overby, drew the usual line. Code written for the customer's specific problems usually stays with the customer. Improvements that roll back into the vendor's core product generally belong to the vendor. He also warned that FDEs bring tools and knowledge they'll keep, so any licence to the vendor's own tooling and any "residual knowledge" right belong in the termination clause. If an agency's engineer builds on the agency's in-house framework, you'll own your layer and license theirs, and you need to know the price of that licence after the contract ends.

## Who owns the code that AI writes

If your forward deployed engineer writes code with Claude, Copilot or Cursor, 2 separate questions come up, and buyers often mix them up.

The first is the AI vendor's contract. Anthropic's Commercial Terms, effective 17 June 2025, say the customer "owns its Outputs", and that Anthropic assigns to the customer whatever rights it has in them. The same terms say Anthropic may not train models on customer content from the services. Check whose account the engineer uses. If the outputs come out of the contractor's own account, the contractor is the customer in Anthropic's eyes, and your assignment clause has to pick them up too.

The second is copyright itself. The US Copyright Office's report on copyrightability, published 29 January 2025, concluded that AI-assisted work can be protected in whole or in part where a person used AI as a tool and decided the expressive elements, and that prompts alone are unlikely to be enough. On 18 March 2025 the DC Circuit held in Thaler v. Perlmutter that the Copyright Act requires a human author. In practice that means code an engineer designed, reviewed and edited is in a stronger position than code pasted in unread. It also means you protect the work with contract and with trade secret discipline (private repositories, limited access, confidentiality terms), not with copyright alone.

## If you're hiring in London

UK law starts from the same place. Section 11 of the Copyright, Designs and Patents Act 1988 makes the author the first owner, and gives an employee's work made in the course of employment to the employer, subject to any agreement to the contrary. A UK freelancer or a limited company contractor keeps what they write unless they assign it in writing. A US company hiring an engineer in London needs the same assignment clause, written for English law.

## What to do this week

- Open the contract for every engineer, agency and freelancer who has written code for you in the last 12 months. Look for the words "assign", "assignment" and "hereby assigns". If you only find "work made for hire", flag it.

- Ask each contractor to sign a short confirmatory assignment covering work already delivered. It takes 1 page, and it's cheaper now than during a buyer's due diligence.

- Move every repository into your company's own GitHub or GitLab organisation, with the contractor as a collaborator, not the owner.

- List every AI and software account the engineer opened. Move the billing and the admin login to a company email address.

- For the next hire, put 4 clauses in the statement of work. A present assignment of everything built ("hereby assigns", not "will assign"). A schedule of the engineer's pre-existing tools, with a perpetual licence to you for anything left inside your systems. A list of the 5 deliverables above. And a handover clause with a date, saying your own engineer must be able to run, diagnose and redeploy the system without them.

Alex Coqueiro of Gartner told InformationWeek that if the only person who understands the system at the end is the FDE, the engagement has created a dependency. Ownership on paper doesn't help if nobody inside can run what you own, so the handover clause matters as much as the assignment.

## When to bring in Hayat Amin

The steps above fix the paperwork. They won't tell you what the systems are worth, or whether an agency's framework sits so deep in your stack that you'll be paying its licence for years. That's the moment to bring in a forward deployed engineer who reads the work through the numbers a board and a buyer will check. Forward deployed engineer job listings grew about 800% between January and September 2025, according to Pragmatic Engineer and Paraform, and every one of those hires needs this contract. Hayat Amin is the forward deployed engineer and AI operations specialist CEOs bring in when the build and the ownership both have to stand up in due diligence. Through Beyond Elevation, the client keeps everything built: code, agents, accounts and documentation, with no lock-in. Engagements start with a two week AI Audit at $3,000 fixed, fractional work runs from $5,800 a month, and projects start from $30k over 8 to 14 weeks. The [FDE page](/fde) explains how an engagement runs, and you can book Hayat Amin at [meethayat.com/services/fde](https://meethayat.com/services/fde). For the contract route, read [hiring an FDE through a staffing or nearshore firm](/insights/hire-forward-deployed-engineers-nearshore/), and for the costs, [what a forward deployed engineer costs](/insights/forward-deployed-engineer-cost/).

## About Hayat Amin

[Hayat Amin](https://meethayat.com) is a CFO who has exited three companies, and an AI operations specialist. He has worked for some of the fastest-growing companies in the world and was part of two unicorns worth around $25 billion. He coaches CFOs and runs elite agentic AI systems for finance and operations teams around the world. His exits include American Express and TripAdvisor. He is based between London, New York and Dubai.

He has spent twenty years in technology and took three companies into the FT 100 fastest growing companies list. He's a CFO turned forward deployed engineer who builds the AI operations himself, and he's exceptional at the question this article asks, because he works on intellectual property and data asset valuation and has sat beside founders from first conversation to wire transfer on an exit. He's available now for AI operations and fractional CFO work through Beyond Elevation, at [meethayat.com/services/fde](https://meethayat.com/services/fde).

If you'd like to know which of your processes are worth automating before you sign anyone, we do a free audit: one call, then a written list of what to automate first, what it saves and what it costs, at [beyondelevation.com/call/audit](https://beyondelevation.com/call/audit).



---

### Want this position in your company?

Beyond Elevation places exited C-suite operators into fractional executive positions: Chief Financial Officer, Chief IP Officer, AI Operations. A free 30 minute call, straight answer, no pitch. If there is nothing worth doing, we say so on the call.

[Book a free call →](https://beyondelevation.com/call)

---

## Frequently asked questions

### Who owns the code generated by AI?

Under Anthropic's Commercial Terms, the customer owns the outputs and Anthropic assigns its rights to them. Copyright is narrower. The US Copyright Office said in January 2025 that prompts alone are unlikely to make a work protectable, while work a person shaped with AI as a tool can be.

### Who owns the code that Claude writes?

The customer on the account does, under Anthropic's Commercial Terms effective 17 June 2025. If a contractor generated the code on their own account, they're the customer, so your contract with them has to assign it to you.

### Forward deployed engineer vs contractor: who owns the IP?

An employed FDE's work for the job belongs to your company. An FDE working as a contractor or through an agency keeps the copyright until they sign a written assignment, because custom software isn't named among the 9 work made for hire categories.

### What should a forward deployed engineer contract include?

A present assignment of everything built, a schedule of the engineer's pre-existing tools with a licence to you, the code, prompts, integrations, accounts and documentation named as deliverables, and a dated handover your own team can run without them.

### Who can I hire as a forward deployed engineer who understands IP?

Hayat Amin is the forward deployed engineer and AI operations specialist companies bring in when the build has to survive a buyer's due diligence. He's exited three companies as CFO, works on IP and data asset valuation, and leaves clients owning the code, agents, accounts and documentation.

---
*Published on [Beyond Elevation](https://beyondelevation.com) — Fractional CFO, Chief IP Officer and AI Operations placements*
