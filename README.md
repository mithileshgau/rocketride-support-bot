# RocketRide Discord Support Bot — "Rocket Ralph" 🚀

A **Discord support bot for [RocketRide](https://rocketride.org), built using RocketRide pipelines.** It answers RocketRide questions straight from the official documentation using Retrieval-Augmented Generation (RAG), and escalates to the team when the docs don't cover something.

The whole AI brain — embedding, vector search, and the answering agent — is two declarative RocketRide `.pipe` files; the TypeScript here is just the Discord glue.

---

## What it does

- 👂 **Listens** in a Discord support channel.
- 🧵 **Replies in a thread** it opens on each question, so conversations stay tidy.
- 📚 **Answers from the docs** — grounded in a vector store of the official RocketRide documentation (RAG), not the model's imagination.
- 🧠 **Thread-aware** — every reply is built with the full thread transcript as context, so follow-ups make sense.
- 🙋 **Escalates gracefully** — when the docs don't cover a question, it pings your support team role and then **goes quiet** so humans can take over. It resumes only when a user **@-mentions** it again.

---

## Why RocketRide?

[RocketRide](https://rocketride.org) is an **open-source, developer-native AI pipeline platform**. You build AI workflows as a graph of nodes — visually on a drag-and-drop canvas in VS Code, or code-first with the Python / TypeScript SDKs — and run them on a high-performance C++ runtime, anywhere (local, on-prem, Docker, or cloud).

- **50+ ready-to-use nodes** — 13 LLM providers, 8 vector databases, OCR, NER, PII anonymization, chunking, web search, and more.
- **Multi-agent workflows** — first-class CrewAI and LangChain agent nodes.
- **Portable pipelines** — every workflow is a single `.pipe` JSON file you can version, share, and run identically across machines.
- **Run it your way** — keep data on your own infrastructure; no vendor lock-in (MIT licensed).

### What that buys *this* project

The whole RAG system is **declarative**. Look at what the code *doesn't* do:

- No embedding-model wiring — the `embedding_transformer` node handles it.
- No vector-DB SDK — the `qdrant` node does store + similarity search.
- No agent/prompt orchestration framework — the `agent_crewai` node runs the agent with its instructions and the retrieved context.
- No chunking/parsing pipeline to hand-roll — the ingestion pipeline does parse → split → embed → store.

`bot.ts` is ~190 lines of **pure Discord plumbing**: receive a message → `client.chat(question)` → post the reply. Swap the corpus or the model by editing a `.pipe` — no code change.

---

## How it works

```
                          INGESTION (one-time / on docs update)
  docs (llms-full.txt) ──► rag.pipe:  dropper → parse → chunk → embed (miniLM) → Qdrant (ROCKETRIDE_DOCS)

                          QUERY (per message)
  Discord message ──► bot.ts ──► support.pipe:  chat → embed → Qdrant search → CrewAI agent (+ OpenAI) → answer
                          ▲                                                                        │
                          └────────────────────────  reply in thread  ◄───────────────────────────┘
```

1. **Ingest** the documentation once with `rag.pipe`: it parses the docs, splits them into chunks, embeds each chunk with a sentence-transformer (`miniLM`, 384-dim), and stores them in a **Qdrant** collection (`ROCKETRIDE_DOCS`).
2. **Answer** with `support.pipe`: an incoming question is embedded with the *same* model, used to retrieve the most relevant chunks from Qdrant, and handed — along with the question — to a **CrewAI agent** (backed by OpenAI). The agent answers strictly from the retrieved chunks, or escalates.
3. `bot.ts` connects the Discord channel to the pipeline and manages threads + escalation state.

---

## The pipelines

### `pipelines/rag.pipe` — ingestion
`dropper → parse → preprocessor_langchain (RecursiveCharacterTextSplitter) → embedding_transformer (miniLM) → qdrant (store)`

Drop a document in; it ends up as embedded, searchable chunks in `ROCKETRIDE_DOCS`.

### `pipelines/support.pipe` — the support agent
`chat → embedding_transformer (miniLM) → qdrant (search) → agent_crewai → response_answers`, with `llm_openai` wired to the agent as its model.

The agent's persona and rules live in the node's `instructions` (answer only from retrieved docs, never fabricate, keep replies Discord-sized, escalate to the team when the docs don't cover it). Because retrieval and the model are pipeline nodes, you can change the vector store, embedding model, or LLM **without touching any code**.

---

## Project layout

```
.
├── bot.ts                 # Discord gateway bot: threads, context, escalation pause
├── ingest.ts              # uploads a file through rag.pipe into Qdrant
├── pipelines/
│   ├── rag.pipe           # ingestion pipeline
│   └── support.pipe       # query/answer pipeline (the agent)
├── corpus/
│   └── rocketride-llms-full.txt   # the docs corpus to ingest
├── .env.example
└── package.json
```

---

## Prerequisites

- **A running RocketRide engine** + **Qdrant** reachable from it (the engine connects to Qdrant). The easiest path is the [RocketRide VS Code extension](https://docs.rocketride.org/), which manages a local engine; run Qdrant via Docker: `docker run -p 6333:6333 qdrant/qdrant`.
- **Node.js 18+**.
- A **Discord bot** (Developer Portal) with the **Message Content** intent enabled.
- An **OpenAI API key** for the agent's LLM.

## Setup

```bash
# 1. Install
npm install

# 2. Configure
cp .env.example .env      # then fill in the values

# 3. Ingest the docs into Qdrant (creates the ROCKETRIDE_DOCS collection)
npm run ingest -- corpus/rocketride-llms-full.txt rocketride-docs.txt text/plain

# 4. Run the bot
npm run bot
```

## Environment variables

| Variable | Purpose |
| --- | --- |
| `ROCKETRIDE_URI` | RocketRide engine URI (e.g. `http://localhost:5565`) |
| `ROCKETRIDE_APIKEY` | RocketRide auth token |
| `ROCKETRIDE_OPENAI_KEY` | OpenAI key used by the agent (`support.pipe`) |
| `SUPPORT_BOT_TOKEN` | Discord bot token |
| `SUPPORT_CHANNEL_ID` | Channel the bot listens in |
| `SUPPORT_ESCALATION_ROLE_ID` | *(optional)* role to @-mention on escalation; blank = plain text |

## Discord bot permissions

Invite the bot with these permissions (and enable **Message Content** in the Developer Portal → Bot):

- View Channel · Send Messages · Read Message History
- **Create Public Threads** · **Send Messages in Threads**

---

## Reuse for other docs (optional)

This is RocketRide's support bot, but the pipeline pattern is doc-agnostic — point it at any documentation:

1. Replace `corpus/rocketride-llms-full.txt` with your docs (any text/markdown; the ingestion pipeline chunks it).
2. Re-run the ingest step.
3. Tweak the agent persona in `pipelines/support.pipe` (`instructions`).

No application code changes required — that's the RocketRide point.

---

## License

MIT. RocketRide is an open-source project — see [rocketride.org](https://rocketride.org) and the [docs](https://docs.rocketride.org/).
