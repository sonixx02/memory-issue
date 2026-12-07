# Synapse — Local-First AI Workspace

Synapse is a browser-based AI chat workspace designed to retain useful context across conversations without operating a dedicated backend.

## Features

- Workspaces, chat history, pinned memories, conversation summaries and snapshots.
- Retrieval-augmented generation (RAG) over previous conversations using hybrid semantic and keyword search.
- Local 384-dimensional MiniLM embeddings generated in a Web Worker with Transformers.js.
- Workspace-scoped Orama vector indexes, overlapping message chunks, recency weighting and bounded index caching.
- Context compilation combining user profile, pinned memories, rolling summaries, retrieved context and recent messages.
- Streaming model integrations for OpenAI, Anthropic, Gemini, OpenRouter and Groq.
- PDF text extraction with PDF.js and local import/export functionality.

## Architecture

React and Vite provide the interface. Dexie manages IndexedDB persistence for workspaces, messages, memory items, snapshots, settings and attachments. The embedding worker runs model inference off the main UI thread. Orama indexes are maintained in memory and rebuilt from local data. The context compiler assembles relevant information before invoking the selected model provider.

## Technology

React, JavaScript, Vite, Tailwind CSS, Dexie, IndexedDB, Transformers.js, Orama, PDF.js, Vitest.

## Getting started

```bash
git clone https://github.com/sonixx02/memory-issue.git
cd memory-issue
npm ci
npm run dev
```

Open the URL printed by Vite. Configure a supported AI provider and API key in Settings where required. The first embedding operation may download model assets.

## Testing and build

```bash
npm run test:run
npm run lint
npm run build
```

Tests cover context compilation, retrieval, summaries, snapshots, caching and database helpers.

## Project structure

- `src/ai/`: context compilation, retrieval, embeddings, model integration and PDF processing.
- `src/db/`: database schema, persistence helpers and import/export.
- `src/components/`: chat, workspace, search, memory and settings interfaces.
- `src/auth/`: local application access interface.

## Privacy and limitations

Local-first storage does not mean fully offline inference: prompts and selected context are sent to the configured external model provider. Browser storage may be cleared or evicted, so export important data. Browser-held API keys should be treated as sensitive. This project does not claim server-side multi-user isolation or production security.

See [LICENSE](LICENSE) for licensing.
