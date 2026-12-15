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

## Products I built

- **DraftLex**: LLM generation of legal documents and lawyer matching on embeddings with an LLM judge. Product, development, QA and releases alone.
- **Dressmi**: visual clothing search with embeddings, hybrid search and LLM reranking. Sole engineer.
- **Zvuk (Zvooq)**: music streaming for Android. Android team lead, five years.
- **Yasno**: online therapy app in Flutter. Architecture and development of the mobile app.
- **FL.ru**: freelance marketplace apps for Android and iOS. Head of Mobile, built from scratch.

Earlier: CTO at Weavers (B2B SaaS for schools), Head of Mobile at TalentTech, co-founder of the Dev Artel mobile studio.

## Work with me

I take on AI products built end to end for a fixed price after a written scope, codebase audits (including AI-written code), and CTO work for a few hours a week.

Telegram: [@rennister](https://t.me/rennister) · [LinkedIn](https://www.linkedin.com/in/renat-sarymsakov)
