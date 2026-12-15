# Renat Sarymsakov

**Founding engineer for LLM products.** RAG, retrieval, agents and the product around them, built and run end to end by one engineer. 15+ years in software: backend, mobile, then AI. Tbilisi, remote.

I work spec-first with supervised coding agents. I write the spec, direct the agents, review and debug what they produce, and own the architecture. The process I use is public: [mjolnir](https://github.com/ragnor-rs/mjolnir).

## What I build

- **Retrieval and RAG:** ingestion into a source-faithful corpus, embeddings, hybrid search (vector plus BM25), LLM reranking, answers that cite the material behind every claim.
- **LLM pipelines with guardrails:** each request shape as its own named pipeline with its own retrieval, prompt and evaluation cases; model output validated against the legal next states before it can change anything; graceful degradation when the model is unavailable.
- **Agentic development process:** orchestrated coding agents with separate critic, researcher and blind test-writer roles, gates between filing, implementation, review and acceptance.
- **Matching and classification:** embedding scores combined with a cached small-model judge; multi-step filtering with confidence thresholds and caching to keep model cost down.
- **The whole product around it:** backend, web, mobile, bots, CI/CD, cloud infrastructure, releases.

## Stack

| Area | What I use |
|---|---|
| Languages | Kotlin, Python, TypeScript, Dart, Java |
| LLM | Claude, OpenAI, Gemini; embeddings, reranking, structured output, server-side tools |
| Retrieval | Postgres with pgvector, Pinecone, BM25 (Lucene) |
| Backend | Ktor, NestJS, Node.js, Spring; PostgreSQL, MongoDB |
| Web and mobile | SvelteKit, Next.js, Nuxt; Flutter, Android (Kotlin, Java) |
| Agents and tooling | Claude Code (plugins, orchestrated workflows), GitHub Actions |
| Infrastructure | Docker, Google Cloud Run, DigitalOcean, Alibaba Cloud |

## Projects in active development

| Project | What is interesting in it | Tech |
|---|---|---|
| [main-brain](https://github.com/ragnor-rs/main-brain) | An assistant over a company's working correspondence. A read-only ingest that deletes nothing, entity recognition over the corpus, four request shapes as separate pipelines, grounding and citation on every claim, and an eval harness that scores retrieval, citations and answers apart. | Kotlin, Postgres with pgvector, Claude |
| [symptree](https://github.com/ragnor-rs/symptree) | Multi-tenant triage and booking for clinics. The LLM has three narrow jobs and is never allowed a clinical decision: every output is checked against a deterministic, versioned decision tree, and the bot falls back to buttons if the model is down. | Kotlin, Ktor, Telegram bot, admin SPA |
| [mjolnir](https://github.com/ragnor-rs/mjolnir) | A development process for AI coding agents as one shared procedure over per-project configuration: file, gate, start, implement, review, deploy, accept. Installed as a Claude Code plugin, with optional orchestration workflows. | Python, Claude Code plugin |
| [event-digest](https://github.com/ragnor-rs/event-digest) | An eight-step LLM pipeline that extracts events from Telegram messages and matches them to interests and schedule, with validation against invented matches, a confidence threshold and multi-tier caching. | TypeScript, OpenAI |

## Products I built

| Product | Engineering | My role |
|---|---|---|
| [DraftLex](https://draftlex.com) | LLM generation of legal documents for a specific deal and jurisdiction; lawyer matching on embeddings with an LLM judge. NestJS, SvelteKit, MongoDB, Google Cloud Run | Product, development, QA and releases alone; before that project manager of a team of six |
| [Dressmi](https://t.me/dressmiapp_bot) | Visual clothing search: marketplace catalogue indexing, AI-generated item descriptions, embeddings, hybrid search, LLM reranking, a distributed job queue. Kotlin, Ktor, Pinecone, Gemini | Sole engineer |
| [Zvuk (Zvooq)](https://zvuk.com) | Music streaming for Android, plus a J2ME client for feature phones. Java, RxJava | Android developer, then Android team lead, five years |
| [Yasno](https://yasno.live) | Online therapy app: video sessions, chat, booking, offline-first storage. Flutter, Agora, Firebase | Architecture and development of the mobile app |
| [FL.ru](https://fl.ru) | Freelance marketplace client for Android and iOS, with a custom integration-testing framework. Flutter, BLoC | Head of Mobile, built from scratch |

Earlier: CTO at Weavers (multi-tenant B2B SaaS for schools), Head of Mobile at TalentTech, co-founder of the Dev Artel mobile studio. Older Android libraries: [sklad](https://github.com/ragnor-rs/sklad), [visum](https://github.com/ragnor-rs/visum), [dali](https://github.com/ragnor-rs/dali).

## Work with me

I take on AI products built end to end for a fixed price after a written scope, codebase audits (including AI-written code), and CTO work for a few hours a week.

Telegram: [@rennister](https://t.me/rennister) · [LinkedIn](https://www.linkedin.com/in/renat-sarymsakov)
