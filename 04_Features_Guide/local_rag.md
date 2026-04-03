# 🔍 Local RAG & Embeddings

You can't fit a 50,000 line repository into an LLM context window. **Retrieval-Augmented Generation (RAG)** is the solution.

LocalMind implements a completely localized RAG pipeline using `internal/rag`.

## The Pipeline

### 1. Ingestion (The Indexer)
When LocalMind loads a workspace for the first time, or after significant Git changes:
1.  It iterates over source files.
2.  It splits them into logical chunks (aided by the AST parser to avoid splitting a function down the middle).
3.  Sends these chunks to the **Ollama Embedding Model** (e.g., `nomic-embed-text`).
4.  Ollama returns a mathematical vector (a list of floating-point numbers) representing the semantic meaning of that chunk.

### 2. Storage
These vectors, along with the source text and file path, are saved into a low-latency **SQLite Database**.

### 3. Retrieval
When a user asks the Sidebar: *"How do we handle JWT authentication?"*
1.  The question is vectorized using Ollama.
2.  The Core Engine performs a Cosine-Similarity search against the SQLite database.
3.  It pulls the top 5 most similar chunks of code (which might be in `auth_utils.go`, `middleware.ts`, and `jwt_secret.yaml`).
4.  These chunks are injected into the *system prompt* before the LLM generates its final answer.

---

## Technical Details

*   **Model Independence**: You can configure which embedding model Ollama uses via VS Code settings.
*   **Privacy**: Because SQLite runs locally and Ollama runs locally, your proprietary business logic never hits an API like OpenAI or Pinecone.
*   **Re-indexing**: We track file hashes. The indexer only recalculates embeddings for files that have been modified since the last save.

> [!TIP]
> The RAG database can get quite large (up to several hundred megabytes for massive monorepos). We store this in the system's temporary AppData/Cache directories so it can easily be purged by the OS if space is needed.
