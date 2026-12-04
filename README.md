# Hi, I'm Paul 👋

I run **[SquadHub](https://squadhub.ai)**, a property-maintenance SaaS platform for property managers and contractors, now in **beta**. A maintenance company in Los Angeles runs on it every day.

**I'm not a developer by background.** In April 2026 I took over SquadHub, a 600k-line platform started in 2020, and I've run it since with AI agents: **Claude, Cursor and Codex**. I decide what gets built, how the money works and when it ships. The agents write and challenge the code.

The code is private. This page is what it looks like from the inside.

## The idea: an agentic UI, not more screens

Most field-service software is a stack of forms. SquadHub is moving to a **dashboard where AI assistants do the first pass and the human approves**:

- **Intake assistant.** It reads incoming texts, emails and website requests, works out what the person wants, and turns each one into a to-do with an intent and a confidence level. It flags safety issues (gas, water, electrical, fire, lockouts) before anything else.
- **Review cards.** The assistant drafts the ticket, the contact or the property link. Staff see a card, check it, and accept or fix it in one click.
- **Dashboard.** It shows "Needs you", "Ready" and "Done for now". Work comes back by itself when a customer replies, an estimate is accepted or an invoice is paid.
- **Assistant voice.** Every time staff rewrite one of the assistant's drafts before sending, it's kept as a lesson. Those lessons become suggested changes to how that company's assistant writes. It drafts replies in English or Spanish.
- **Assistant reports.** A scheduled review of the assistants' work.

Under that sits a full operations platform:

- tickets, estimates, change orders, scheduling and invoicing;
- a multi-level **contractor hub**: a company can pass a job to a subcontractor, who can pass it on again, with commission and settlement at each level;
- **Stripe Connect** payments (bank and card);
- Twilio SMS and SendGrid email.

## How big it is

| Repo | What it is | Stack | Size |
|---|---|---|---|
| **api** | Backend for every app | Java 11 · Spring Boot · PostgreSQL · Stripe · Twilio · SendGrid · Firebase · WebSockets | ~302k lines, 1,428 Java files, 66 REST controllers, ~600 endpoints, 89 JPA entities |
| **fe** | Staff app (managers, contractors, admins) | React 18 · Vite 5 · TypeScript 5.8 · TanStack Query · Jotai · MUI · Tailwind · a little ReScript | ~278k lines, ~1,100 source files |
| **cd** | Customer dashboard (tenants and owners, OTP sign-in) | Next.js · React · Recoil · Tailwind | ~33k lines |
| **fso** | Field technician app | React 18 · Vite · Firebase push · Tailwind | ~11k lines |
| **tests** | End-to-end suite | Playwright · TypeScript | 321 specs, ~102k lines |

**Tests:**

- api: 360 test classes, 4,328 `@Test` methods.
- Staff app: 247 test files, 2,456 test cases (Vitest and Jest).
- End to end: 321 Playwright specs, run on desktop and mobile.

**Environments:** production and playground for every app, on Heroku (api), Netlify (web apps) and Vercel (marketing site).

## How I build it: a team of AI agents

I don't write the code myself. I write the rules the agents work by, decide each product and money question, and approve every release. Each agent has a defined role:

- **Claude** plans, writes the briefs and reviews the code. One Claude session is the **"GitHub manager"**, and it is the only one allowed to create branches, commit, merge, release or run database scripts. Every release is checked against what's live afterwards.
- **Cursor** writes the code, each job in its own work folder, from a brief that's already been agreed.
- **Codex** and **Cursor** challenge every brief independently before any code is written. Each answers the same numbered questions from the code itself, and their answers are compared point by point. The rule for every agent: *don't guess, read the code first.*
- **Money rules** (who pays whom, fees, commission) are written as signed decision memos before they're coded. There are 29 so far.

The working hub behind this has:

- about 1,600 markdown docs;
- about 1,500 briefs, challenge prompts and reviews;
- more than 540 commits since April.

**Since April 2026:**

- about 900 commits to the api and staff app;
- about 350k lines added;
- 1,871 GitHub contributions in the last year.

## Links

- 🌐 [squadhub.ai](https://squadhub.ai): the product
- 🔐 [squadhub.pro](https://squadhub.pro): the live app (sign-in)
- 🔧 [fso.squadhub.pro](https://fso.squadhub.pro): the field technician app (sign-in)
