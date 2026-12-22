# Renat Sarymsakov

**Founding and forward-deployed engineer for LLM products.** I build RAG, retrieval, agents and the product around them end to end, often inside someone else's business: on their stack, their data and their deadline, then hand the result over to their team. 15+ years in software: backend, mobile, then AI. Tbilisi, remote.

I work spec-first with supervised coding agents. I write the spec, direct the agents, review and debug what they produce, and own the architecture. The process I use is public: [mjolnir](https://github.com/ragnor-rs/mjolnir).

## What I build

- **Retrieval and RAG:** ingestion into a source-faithful corpus, embeddings, hybrid search (vector plus BM25), LLM reranking, answers that cite the material behind every claim.
- **LLM pipelines with guardrails:** each request shape as its own named pipeline with its own retrieval, prompt and evaluation cases; model output validated against the legal next states before it can change anything; graceful degradation when the model is unavailable.
- **Agentic development process:** orchestrated coding agents with separate critic, researcher and blind test-writer roles, gates between filing, implementation, review and acceptance.
- **Tool-using agents with limits:** the model gets tools inside granted folders, approval before sensitive calls, caps and an audit log. Public, early stage: [angreal](https://github.com/ragnor-rs/angreal), a harness for local LLMs in Go.
- **Matching and classification:** embedding scores combined with a cached small-model judge; multi-step filtering with confidence thresholds and caching to keep model cost down.
- **The whole product around it:** backend, web, mobile, bots, CI/CD, cloud infrastructure, releases.

## How I work inside a client's stack

- **Scope first:** what is needed, what is not, and how it will be accepted, agreed in writing before the build.
- **On what already runs:** the client's repositories, accounts, tracker and APIs, starting with an audit when the codebase is not mine.
- **Releases made routine:** PR checks, staging, acceptance tests that block a bad release, rollback.
- **Handover:** the code and infrastructure belong to the client, with documentation and a release their team can run without me.

## Stack

| Area | What I use |
|---|---|
| Languages | Kotlin, Python, TypeScript, Go, Dart, Java |
| LLM | Claude, OpenAI, Gemini; embeddings, reranking, structured output, server-side tools |
| Retrieval | Postgres with pgvector, Pinecone, BM25 (Lucene) |
| Backend | Ktor, NestJS, Node.js, Spring; PostgreSQL, MongoDB |
| Web and mobile | SvelteKit, Next.js, Nuxt; Flutter, Android (Kotlin, Java) |
| Agents and tooling | Claude Code (plugins, orchestrated workflows), GitHub Actions |
| Infrastructure | Docker, Google Cloud Run, DigitalOcean, Alibaba Cloud |

## Products I built

- **DraftLex**: LLM generation of legal documents and lawyer matching on embeddings with an LLM judge. Founding engineer: product, architecture, development, QA and releases.
- **Dressmi**: visual clothing search with embeddings, hybrid search and LLM reranking. Sole engineer.
- **A B2B software vendor's site and analytics**: embedded with the client's team as the only developer. Audit with 63 findings, roadmaps, CI/CD, releases, analytics moved into their own GitHub organisation.
- **Zvuk (Zvooq)**: music streaming for Android. Android team lead, five years; a player library that a partner embedded in its own app.
- **Yasno**: online therapy app in Flutter. Built with my studio inside the client's own repositories and store accounts; 4.8 stars on 7,200+ App Store reviews.
- **FL.ru**: freelance marketplace apps for Android and iOS. Head of Mobile, built from scratch.

Earlier: CTO at Weavers (B2B SaaS for schools), Head of Mobile at TalentTech, co-founder of the Dev Artel mobile studio.

## Work with me

I take on AI products built inside your stack for a fixed price after a written scope, embedded work on an existing product by the hour, codebase audits (including AI-written code), and CTO work for a few hours a week. Open to Founding Engineer, AI Engineer and Forward Deployed Engineer roles.

Telegram: [@rennister](https://t.me/rennister) · [LinkedIn](https://www.linkedin.com/in/renat-sarymsakov)
