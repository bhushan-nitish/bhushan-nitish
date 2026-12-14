# Nitish Bhushan

**Co-founder & CTO @ [Briskk](https://briskk.ai) · I build AI systems that run in production, and the AI-driven engineering process that ships them every day · ex-Coinbase, Walmart Labs**

13+ years building commerce and high-scale systems at Omuni, Walmart Labs and Coinbase. Now Co-founder & CTO of Briskk, where I lead product, AI and engineering for an AI platform that helps high-ticket retail brands close the sales they would otherwise lose. It is live with multiple retail brands across a 40+ store footprint and has handled 20,000+ customer conversations.

I work from first principles: take the business problem, find the constraint, and build the system and the process that solve it.

## Experience

| | |
|---|---|
| **Briskk AI**, Co-founder & CTO: led product, AI and engineering, with a team of up to 7 engineers, now alongside AI coding agents | May 2024 - present |
| **Coinbase**, Senior Software Engineer: crypto payment and send flows used by Coinbase customers, from database design and GraphQL to the web and mobile app (React Native); part of the move from a Rails monolith to services | Dec 2021 - May 2024 |
| **Walmart Labs India**, Senior Software Engineer: order history and tracking | Jul 2019 - Dec 2021 |
| **Omuni (Arvind Internet)**, Software Development Engineer: omnichannel retail | Nov 2016 - Jul 2019 |
| **Moonraft Innovation Labs**, Senior Front-end Developer: internet banking | Jun 2013 - Nov 2016 |

## What Briskk does

A brand's CRM, ERP and online store record what happened to every enquiry. They don't make the next thing happen, so enquiries go cold and sales are lost. Briskk reads those systems and the customer conversation, works out why each open enquiry is stuck, picks the next step, gets it done by the customer, the sales staff or the system, and reports the outcome in rupees.

- **The AI proposes; code decides.** Every write that matters passes fixed checks before it reaches the brand's systems.
- **Integrations:** Shopify, Zoho CRM, ERPNext, Salesforce, Freshsales and WhatsApp Business; Odoo being integrated now.
- **Reliability:** evaluation on replayed conversations, replay tests, tracing, cost and latency per task, and about 35 written incident reviews.
- **Infrastructure:** multi-tenant backends on AWS (EC2, Linux), Docker, CI/CD with GitHub Actions, DNS and email authentication.

## How we build: AI agents, with checks around them

Since mid-2025, AI coding agents (Claude Code) write most of Briskk's code. I set the architecture and the rules; automated checks enforce them.

- **One owner per area.** Each agent session owns one part of the system and hands work to the next in writing. Every decision is recorded.
- **Reviewed before merge.** Scripts block known mistakes before they run. A second AI agent that did not write a change reviews it, and a separate step verifies it.
- **Safe deploys.** Releases go out automatically with a health check and an automatic rollback.
- **Checks that are tested.** Every night we plant known faults to confirm the checks still catch them.

It ships changes for live brands every day. Work done with Claude carries its co-author credit.

## Selected public proof

- **[Case study: Briskk, from systems of record to systems of execution (PDF)](https://github.com/bhushan-nitish/bhushan-nitish/blob/main/Briskk-Case-Study.pdf)**: what we built, how we build it, and one failure traced start to finish.
- **[completion-claim-kit](https://github.com/bhushan-nitish/completion-claim-kit)**: when an AI agent says "done", is it? 40 completion claims from our agents, 11 of them planted false, four judges. Checked against the code itself, a simple rule caught all 11.
- **[Briskk: WhatsApp Store-Staff Copilot for Retail](https://devpost.com/software/briskk-whatsapp-store-staff-copilot-for-retail)**: submitted to the Accel + Anthropic Dev Day Community Showcase.

## Stack

**Python · FastAPI · Elixir · Phoenix · TypeScript · Node · React · React Native · Expo · PostgreSQL · pgvector · MongoDB · Redis · AWS · Docker · GitHub Actions · OpenTelemetry · Grafana · Claude Code**

## Work with me

I take a small number of fractional CTO and architecture engagements: a 2-week production readiness review of an AI agent or workflow ([see a sample report](https://github.com/bhushan-nitish/bhushan-nitish/blob/main/Sample-Readiness-Review.md)), or a 4-week pilot that puts one workflow into production on your own systems.

Based in Bengaluru (IST); overlaps US mornings and European working hours. Fractional from 10-15 hours a week.

[LinkedIn](https://www.linkedin.com/in/nitishbhushan02/) · [Book a 20-minute call](https://calendar.app.google/7gc7M4DwgjXxYRMr7)
