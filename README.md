# Discord Docs Support Bot (RAG) 🤖

A generic, **doc-agnostic Discord support bot**: point it at your product's documentation and it answers users' questions in Discord using Retrieval-Augmented Generation (RAG), escalating to your team when the docs don't cover something.

The AI brain — embedding, vector search, and the answering agent — is built entirely on [**RocketRide**](https://rocketride.org) pipelines (two declarative `.pipe` files). The TypeScript here is just the Discord glue.

---

## What it does

- 👂 **Listens** in a Discord support channel.
- 🧵 **Replies in a thread** it opens on each question, so conversations stay tidy.
- 📚 **Answers from your docs** — grounded in a vector store of *your* documentation (RAG), not the model's imagination.
- 🧠 **Thread-aware** — every reply is built with the full thread transcript as context, so follow-ups make sense.
- 🙋 **Escalates gracefully** — when the docs don't cover a question, it pings your support-team role and then **goes quiet** so humans can take over. It resumes only when a user **@-mentions** it again.

---

## Why RocketRide?

[RocketRide](https://rocketride.org) is an **open-source, developer-native AI pipeline platform**. You build AI workflows as a graph of nodes — visually on a drag-and-drop canvas in VS Code, or code-first with the Python / TypeScript SDKs — and run them on a high-performance C++ runtime, anywhere (local, on-prem, Docker, or cloud).

- **50+ ready-to-use nodes** — 13 LLM providers, 8 vector databases, OCR, NER, PII anonymization, chunking, web search, and more.
- **Multi-agent workflows** — first-class CrewAI and LangChain agent nodes.
- **Portable pipelines** — every workflow is a single `.pipe` JSON file you can version, share, and run identically across machines.
- **Run it your way** — keep data on your own infrastructure; no vendor lock-in (MIT licensed).

### What that buys this project

The whole RAG system is **declarative**. Look at what the code *doesn't* do:

- No embedding-model wiring — the `embedding_transformer` node handles it.
- No vector-DB SDK — the `qdrant` node does store + similarity search.
- No agent/prompt orchestration framework — the `agent_crewai` node runs the agent with its instructions and the retrieved context.
- No chunking/parsing pipeline to hand-roll — the ingestion pipeline does parse → split → embed → store.

`bot.ts` is ~190 lines of **pure Discord plumbing**: receive a message → `client.chat(question)` → post the reply. Swap the docs or the model by editing a `.pipe` — no code change.

---

## How it works

```
                          INGESTION (one-time / on docs update)
  your docs file ──► rag.pipe:  dropper → parse → chunk → embed (miniLM) → Qdrant (DOCS)

                          QUERY (per message)
  Discord message ──► bot.ts ──► support.pipe:  chat → embed → Qdrant search → CrewAI agent (+ LLM) → answer
                          ▲                                                                       │
                          └────────────────────────  reply in thread  ◄──────────────────────────┘
```

1. **Ingest** your documentation once with `rag.pipe`: it parses the docs, splits them into chunks, embeds each chunk with a sentence-transformer (`miniLM`, 384-dim), and stores them in a **Qdrant** collection (`DOCS`).
2. **Answer** with `support.pipe`: an incoming question is embedded with the *same* model, used to retrieve the most relevant chunks from Qdrant, and handed — with the question — to a **CrewAI agent**. The agent answers strictly from the retrieved chunks, or escalates.
3. `bot.ts` connects the Discord channel to the pipeline and manages threads + escalation state.

---

## The pipelines

### `pipelines/rag.pipe` — ingestion
`dropper → parse → preprocessor_langchain (RecursiveCharacterTextSplitter) → embedding_transformer (miniLM) → qdrant (store)`

Drop a document in; it ends up as embedded, searchable chunks in the `DOCS` collection.

### `pipelines/support.pipe` — the support agent
`chat → embedding_transformer (miniLM) → qdrant (search) → agent_crewai → response_answers`, with `llm_openai` wired to the agent as its model.

The agent's persona and rules live in the node's `instructions` (answer only from retrieved docs, never fabricate, keep replies Discord-sized, escalate to the team when the docs don't cover it). **Edit these to set your product name, tone, and escalation team.** Because retrieval and the model are pipeline nodes, you can change the vector store, embedding model, or LLM **without touching any code**.

---

## Quick start

> **Prerequisites:** a running [RocketRide](https://docs.rocketride.org/) engine + **Qdrant** reachable from it (`docker run -p 6333:6333 qdrant/qdrant`), **Node.js 18+**, a **Discord bot** (with the Message Content intent), and an LLM API key for the agent.

```bash
# 1. Install
npm install

# 2. Configure
cp .env.example .env      # then fill in the values

# 3. Add your docs and ingest them (creates the DOCS collection)
#    drop a file in corpus/ (or use any path)
npm run ingest -- corpus/your-docs.txt your-docs.txt text/plain

# 4. Customize the agent
#    edit pipelines/support.pipe `instructions` → your product name, tone, escalation team

# 5. Run the bot
npm run bot
```

## Environment variables

| Variable | Purpose |
| --- | --- |
| `ROCKETRIDE_URI` | RocketRide engine URI (e.g. `http://localhost:5565`) |
| `ROCKETRIDE_APIKEY` | RocketRide auth token |
| `ROCKETRIDE_OPENAI_KEY` | LLM key used by the agent (`support.pipe`) |
| `SUPPORT_BOT_TOKEN` | Discord bot token |
| `SUPPORT_CHANNEL_ID` | Channel the bot listens in |
| `SUPPORT_ESCALATION_ROLE_ID` | *(optional)* role to @-mention on escalation; blank = plain text |

## Discord bot permissions

Invite the bot with these permissions (and enable **Message Content** in the Developer Portal → Bot):

- View Channel · Send Messages · Read Message History
- **Create Public Threads** · **Send Messages in Threads**

---

## License

MIT. Built on [RocketRide](https://rocketride.org) — see the [docs](https://docs.rocketride.org/).
