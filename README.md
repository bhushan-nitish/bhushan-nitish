# Nitish Bhushan

**Co-founder & CTO @ [Briskk](https://briskk.ai) · I built an agent-native software factory that ships production software every day · ex-Coinbase, Walmart Labs**

13+ years building commerce and high-scale systems at Omuni, Walmart Labs and Coinbase. Now Co-founder & CTO of Briskk, where I lead product, AI and engineering for a vertical AI revenue-execution platform for high-ticket retail. It is live with multiple retail brands across a 40+ store footprint and has handled 20,000+ customer conversations.

I work from first principles: take the business problem, find the constraint, and build the system and the process that solve it.

## How I build: an agent-native software factory

Since mid-2025 I have built Briskk's engineering as a software factory. AI coding agents do most of the building. I set the direction, the architecture and the rules.

- **Parallel owners.** Ten Claude Code threads, each owning one area, hand work to each other in writing. Every ruling is recorded.
- **Checks before merge.** Hooks refuse known wrong actions before they run. A critic agent that did not write a change reviews it, and a separate verify step checks it again.
- **Automatic deploys.** A deploy box ships the core services with a health check and rollback, and freezes itself after two rollbacks in a day.
- **Proof the checks work.** Nightly runs plant known faults to confirm the checks still fire.

What that looked like, 7 to 13 December 2026:

- 558 pull requests merged, about 80 a day, across the two core product services and the factory's own tooling.
- 1,532 agent jobs (build, fix, critic, verify) across all repositories.

It ships changes for live brands every day. Work done with Claude carries its co-author credit.

## What I own

Seven repositories (Elixir/Phoenix, Python/FastAPI, Node, React), the AWS infrastructure, the deploys and the security of the whole platform.

## What it delivers

Revenue execution. For every open enquiry on any channel, the platform works out why it is stuck, picks the next best action, gets it done (by the customer, staff or the system), and proves the outcome in rupees. The leakage and attribution reports show that money to the brand.

- **Systems of record to systems of execution:** agents that read CRM, ERP, commerce and messaging data and act on it, in any vertical. Integrations with Shopify, Zoho CRM, ERPNext, Salesforce, Freshsales and WhatsApp Business; Odoo being integrated now.
- **Production AI agents:** stateful runtimes, context, next-best actions and checked execution, on models chosen per task for cost, accuracy and latency together.
- **Agent reliability:** deterministic validation, replay and evaluation, observability, incident analysis.
- **Platform and infrastructure:** multi-tenant backends, events, APIs; AWS (EC2, Linux), Docker, CI/CD with GitHub Actions, DNS and email authentication.

## Selected public proof

- **[Case study: Briskk, from systems of record to systems of execution (PDF)](https://github.com/bhushan-nitish/bhushan-nitish/blob/main/Briskk-Case-Study.pdf)**: what we built, the factory behind it, and one failure traced start to finish.
- **[completion-claim-kit](https://github.com/bhushan-nitish/completion-claim-kit)**: when is an agent's "done" really done? 40 completion claims from our agents, 11 seeded false, four judges. Checked against the repository, an exact rule caught all 11.
- **[Briskk: WhatsApp Store-Staff Copilot for Retail](https://devpost.com/software/briskk-whatsapp-store-staff-copilot-for-retail)**: submitted to the Accel + Anthropic Dev Day Community Showcase.

## Stack

**Python · FastAPI · Elixir · Phoenix · TypeScript · Node · React · React Native · Expo · PostgreSQL · pgvector · MongoDB · Redis · AWS · Docker · GitHub Actions · OpenTelemetry · Grafana · Claude Code**

## Work with me

I take a small number of fractional CTO and architecture engagements: a 2-week production readiness review of an AI agent or workflow, or a 4-week pilot that puts one workflow into production on your own systems.

[LinkedIn](https://www.linkedin.com/in/nitishbhushan02/) · [Book a 20-minute call](https://calendar.app.google/7gc7M4DwgjXxYRMr7)
