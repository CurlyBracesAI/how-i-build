# Consulting Profile

Dec 1, 2026 · @Andrew Collecott

## Headline

AI Product Builder and Operator | AI agents and apps that streamline business operations | CRM and workflow automation, any industry

## Summary

I design and ship AI agents and applications that sit on top of, and alongside, the tools a business already runs. I have built several multi-agent apps from scratch, taking each from initial concept through architecture, deployment, beta, and daily operation.

I build with AI coding agents under a spec-driven process. I write the specifications, architecture, and decision records, the agents write the code, and I test, deploy, and operate the result. I run a small team of AI agents with defined roles (an architect that audits and reviews, a developer that implements, an interface developer and a planning assistant), working through a shared handoff log with written approvals, independent, adversarial review and saved regression tests before anything is released. I often run the architect role across two tools to get competing views on a change. My focus is AI that is safe to put in front of customers: staged workflows, human-in-the-loop review of AI-drafted messages before they are sent, and infrastructure designed for HIPAA-regulated data.

I come to this as an operator. I founded Wellspring Suites, which matches therapists and wellness professionals with office space from a network of over 100 partner suites across New York, and have run it since 2020. AI agents now handle its client onboarding, shortlist reports, introductions, tour scheduling, and follow-ups. I built these systems to solve problems in my own businesses and those of my clients.

## Best fit

Companies that want an AI agent or app built to streamline their operations. I can work directly with owners and management to agree the brief and framework, or sit with non-technical teams such as sales and operations to map their process and automate it.

## Selected work

**RosieCare: patient engagement platform for psychotherapy practices** (founder and product architect, developed with The Flatiron Center for Psychotherapy)

- Multi-tenant SaaS, in beta with group practices, that captures patient inquiries by email, phone, and web form, drafts stage-appropriate outreach, and runs follow-up sequences.
- Human in the loop: every AI-drafted patient message is reviewed by a clinician before sending, through a one-tap mobile web flow.
- Nine-stage patient journey across three phases (first outreach, re-engagement, appointments), with each practice choosing who speaks at each stage (director, coordinator or treating therapist), role-based permissions, inbound email pipeline and SMS messaging.
- Linked to the practice's EHR (SimplePractice) through a dedicated team member account: it detects booked consults from the practice calendar, offers appointment times only from each therapist's verified calendar availability, and hands the patient over at the first regular session. Deeper EHR integrations are on the roadmap.
- Secure patient portal: therapist-to-patient messaging through a private link with no patient login, messages encrypted at rest, a full audit trail, and no AI access to the conversation.
- Designed for HIPAA-regulated data: runs on AWS under a signed BAA, with an encrypted, private-network database, AI inference through AWS Bedrock, and a single privacy gate in front of every AI call.

**RosieRE: AI onboarding agent for Wellspring Suites** (founder and builder) — a platform consisting of about 15 AI agents, each automating one stage of the client onboarding journey.

- Built on top of Pipedrive, replacing a Make.com automation. Pipedrive is the first CRM supported, with others planned. It parses inquiries from web forms, email, voicemail, and SMS, screens about 100 partner listings with deterministic rules, then uses AI to rank the matches and draft a shortlist.
- About 15 agents run the full pipeline: intake & shortlists, survey updates, shortlist-only regeneration, location-partner introductions, partner notifications, intro follow-ups, tours, tour follow-ups, triage reports, partner check-ins, morning follow-ups (update summaries → make decisions → write drafts), and three backlog-triage stages (introduced to owner, in conversation with owner, actively touring).
- A three-step daily follow-up workflow: Rosie keeps a saved summary of each active client's full history, decides office by office whether to contact the client, the owner, both or nobody, then writes one consolidated email and text per person.
- Human in the loop: only the first-touch welcome sends automatically. Everything after that is saved as an unsent draft that I review, edit, and send one at a time.
- Safeguards built in: sender identity is never guessed, partners see only their own locations, recipients are re-verified before sending, and a failed step holds the draft instead of sending it.
- Claude models chosen per task (extraction, ranking, decisions and drafting), with every call traced in Langfuse for audit and cost tracking, and each confirmed drafting fault saved as a regression test.
- In daily use, saving about 30 hours of manual work a week.

## Currently building

- **RosieCare:** an AI chatbot and AI phone assistant so patients can book a consultation 24 hours a day, automatic appointment confirmations and reminders from fixed, approved templates, and deeper integrations with the EHRs practices already use.
- **RosieRE:** support for CRMs beyond Pipedrive, so the same agents can run on top of other businesses' existing systems.

## Stack used

- **RosieCare:** TypeScript, React, Node.js/Express, PostgreSQL, Drizzle ORM, AWS (ECS Fargate, RDS, Bedrock, SES, SNS, S3, Secrets Manager), GitHub Actions, Google Calendar API, Claude models, Textmagic.
- **RosieRE:** TypeScript, Node.js/Express, PostgreSQL, Railway, Pipedrive API, Fastmail, LangChain, Langfuse, Claude models, Postmark, Textmagic, Doppler.
- **Built with:** Codex, Claude Code, Cline (VS Code), Cursor, Cowork and Hermes.

## Availability

10–20 hours per week, flexible-term engagements, 1099. New York (Eastern Time), remote or on-site in NYC.

## Links

- How I Build: [github.com/CurlyBracesAI/how-i-build](https://github.com/CurlyBracesAI/how-i-build)
- RosieCare: [rosie.curlybraces.ai](https://rosie.curlybraces.ai/)
- Wellspring Suites: [wellspringsuites.com](https://www.wellspringsuites.com/)
- Curly Braces: [curlybraces.ai](https://curlybraces.ai/)
