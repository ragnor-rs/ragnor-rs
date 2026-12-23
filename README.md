# Renat Sarymsakov

**Founding and forward-deployed engineer for LLM products.** I build AI products end to end, often inside someone else's business: on their stack, their data and their deadline, then hand the result over to their team. 15+ years in software: backend, mobile, then AI. Tbilisi, remote.

I work spec-first with supervised coding agents. I write the spec, direct the agents, review and debug what they produce, and own the architecture.

## Products I built

| Product | What it does | My role |
|---|---|---|
| [DraftLex](https://draftlex.com) | Legal documents for a specific deal and jurisdiction, and a matched lawyer | Founding engineer: product, architecture, development, QA and releases |
| [Dressmi](https://t.me/dressmiapp_bot) | Finds similar clothes on marketplaces from an outfit photo; 500,000+ products indexed | Sole engineer; working prototype in under 3 months |
| B2B software vendor | Corporate site and lead analytics | Embedded with the client's team as the only developer: audit with 63 findings, roadmaps, CI/CD, releases, analytics moved into their own GitHub organisation |
| [Zvuk (Zvooq)](https://zvuk.com) | Music streaming; 5 million app downloads by mid-2016 | Android team lead, five years on the product; built a player library that a partner embedded in its own app |
| [Yasno](https://yasno.live) | Online therapy; 4.8 stars on 7,200+ App Store reviews | The mobile app, built with my studio inside the client's own repositories and store accounts |
| [FL.ru](https://fl.ru) | Freelance marketplace | Head of Mobile: the Android and iOS app from scratch |

Earlier: CTO at Weavers (B2B SaaS for schools), Head of Mobile at TalentTech, co-founder of the Dev Artel mobile studio.

## Open source

| Project | What it does | Worth a look |
|---|---|---|
| [main-brain](https://github.com/ragnor-rs/main-brain) | Contact status, draft replies and call briefs from a company's Telegram history | Every claim cites its source; scored on 41 published evaluation cases |
| [symptree](https://github.com/ragnor-rs/symptree) | Patient triage and booking for clinics, in Telegram | The model never makes a clinical decision: each answer is checked against a decision tree |
| [angreal](https://github.com/ragnor-rs/angreal) | Runs a local LLM with tools, inside the folders and limits you grant | Approval before the tools you mark, and a log of every call; early stage |
| [event-digest](https://github.com/ragnor-rs/event-digest) | Finds events in Telegram that fit your interests, city and free time | Plain code filters first and model answers are cached, so reruns are cheap |
| [mjolnir](https://github.com/ragnor-rs/mjolnir) | One development process for AI coding agents, over a team's own repository, tracker and checks | I ship production releases on it |

## What I build

- **Search and answers over your data:** RAG, vector and keyword search, reranking, answers that cite their source.
- **AI that stays within limits:** model output is checked before it can change anything, sensitive steps need approval, and the product keeps working when the model is down.
- **Matching and classification:** embeddings plus a small, cached model as the judge, to keep costs down.
- **The product around it:** backend, web, mobile, bots, CI/CD, cloud infrastructure, releases.

## How I work inside a client's stack

- **Scope first:** what is needed, what is not, and how it will be accepted, agreed in writing before the build.
- **On what already runs:** the client's repositories, accounts, tracker and APIs, starting with an audit when the codebase is not mine.
- **Releases made routine:** PR checks, staging, acceptance tests that block a bad release, rollback.
- **Handover:** the code and infrastructure belong to the client, with documentation and a release their team can run without me.

## Stack

| Area | What I use |
|---|---|
| Languages | Kotlin, Python, TypeScript, Go, Dart, Java |
| LLM | Claude, OpenAI, Gemini; embeddings, reranking, structured output, tool use |
| Retrieval | Postgres with pgvector, Pinecone, BM25 (Lucene) |
| Backend | Ktor, NestJS, Node.js, Spring; PostgreSQL, MongoDB |
| Web and mobile | SvelteKit, Next.js, Nuxt; Flutter, Android (Kotlin, Java) |
| Agents and tooling | Claude Code (plugins, orchestrated workflows), GitHub Actions |
| Infrastructure | Docker, Google Cloud Run, DigitalOcean, Alibaba Cloud |

## Work with me

- **An AI product built inside your stack,** for a fixed price after a written scope
- **Embedded in your team by the hour,** on an existing product
- **A codebase audit,** AI-written code included
- **CTO for a few hours a week**

Open to Founding Engineer, AI Engineer and Forward Deployed Engineer roles.

Telegram: [@rennister](https://t.me/rennister) · [LinkedIn](https://www.linkedin.com/in/renat-ai-engineer)
