# corpus/

Put your product's documentation here (any `.txt` / `.md` — a single concatenated
docs file works well, e.g. an `llms-full.txt` export), then ingest it into the
vector store:

```bash
npm run ingest -- corpus/your-docs.txt
```

The ingestion pipeline (`../pipelines/rag.pipe`) parses, chunks, embeds, and stores
it in the Qdrant `DOCS` collection that the support bot searches.
