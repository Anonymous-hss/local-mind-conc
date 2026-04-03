# 🧠 Ch 03: Context & Repository Memory

LocalMind's superpower is its ability to understand **not just the current file, but the entire project**. This is handled by two main systems: `ctxbuilder` and **Repository Memory**.

---

## 🏗️ Context Building (`internal/ctxbuilder`)

Feeding an LLM the *wrong* or *too much* context is inefficient and expensive. LocalMind solves this problem with its **Context Budgeting** system.

### 1. Cursor Context (`cursor_context.go`)
*   **Purpose**: The most immediate context around the cursor.
*   **Logic**: Captures a fixed number of lines above and below the cursor, focusing on the current function or block.

### 2. Import Resolver (`import_resolver.go`)
*   **Purpose**: Follows the code's dependencies.
*   **Logic**: If you are editing a file that imports `utils.go`, the system automatically resolves those imports and pulls in relevant definitions. This allows the model to understand the *full scope* of your code's API.

### 3. Git Context (`git_context.go`)
*   **Purpose**: Context focused on what has changed.
*   **Logic**: Analyzes `git diff` to provide a summary of the current branch's changes. This is incredibly helpful when asking questions like "What did I break in the last 15 minutes?"

### 4. Context Budgeting (`context_budget.go`)
*   **Purpose**: Token limits.
*   **Logic**: Prioritizes different types of context to ensure we don't exceed the model's window, making room for only the *most relevant* data.

---

## 📦 Repository Memory (`internal/memory` & `internal/rag`)

For information that isn't in your currently open files, LocalMind uses its **Repository Memory (SRM)** and **RAG (Retrieval-Augmented Generation)**.

### 1. Structured Repo Memory (SRM)
*   **Storage**: An internal SQLite-based store (`store.go`).
*   **Purpose**: Maps out the codebase structurally (which functions call which, where classes are defined, etc.).
*   **Inference**: The system can infer project-wide patterns by looking at structural trends.

### 2. Integrated RAG (`internal/rag`)
*   **Embeddings**: LocalMind uses a local embedding model to turn code snippets into "vectors".
*   **Retrieval**: When you ask a question, the system searches the memory for snippets with the most **semantic similarity**.
*   **Benefit**: Find code you don't even know the name of (e.g., searching for "where do we handle the login logic?").

---

## 🚦 Data Lifecyle

```mermaid
graph TD
    Files[Local Files] -->|Parser & Embedder| Memory[Repo Memory]
    Memory -->|Search & Retrieval| Ctx[Context Builder]
    Live[Active Editor State] -->|Cursor & Git| Ctx
    Ctx -->|Prompt Construction| Prompt[Final LLM Prompt]
```

---

> [!TIP]
> You can influence how much context is used by adjusting the **Context Budget** in the settings. This is useful for optimizing performance based on your machine's hardware.
