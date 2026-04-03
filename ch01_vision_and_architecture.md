# 🏛️ Ch 01: Vision & Architecture

LocalMind is designed to be a high-performance, privacy-first AI coding assistant that lives entirely on your machine. To achieve this, it uses a **Split-Process Architecture**.

## 🚀 The Vision

Modern AI tools often trade off performance or privacy for convenience. LocalMind's vision is:
1.  **Privacy First**: No code leaves the local machine. Everything is processed locally via Ollama or similar local LLM runtimes.
2.  **Ultra-Low Latency**: Performance should be near-instant for inline completions and UI feedback.
3.  **Deep Code Understanding**: Not just textual, but structural. LocalMind uses AST (Abstract Syntax Tree) parsing to understand the codebase.

## 🏗️ Split-Process Design

LocalMind is split into two primary components:

### 1. The VS Code Extension (TypeScript)
*   **Role**: User Interface and Editor Integration.
*   **Responsibility**: Managing the VS Code API, rendering custom views, capturing editor state (cursor position, file changes), and providing inline completion UI.
*   **Why TS?**: Native language for VS Code extensions, easy access to VS Code APIs.

### 2. The Core Engine (Go)
*   **Role**: The "Brain" and Heavy Lifter.
*   **Responsibility**: Complex orchestration, AST-based repo memory, semantic search, managing token budgets, and communicating with Ollama.
*   **Why Go?**: High-concurrency performance, memory efficiency, and the ability to compile to a single, fast binary.

---

## 🔁 High-Level Data Flow

```mermaid
graph LR
    VSCode[VS Code UI] <-->|JSON-RPC| Core[Go Core Engine]
    Core <-->|REST/Streams| Ollama[Ollama Runtime]
    Core <-->|AST Parsing| Files[Project Files]
    Core <-->|Vector/SQL| Memory[Repo Memory]
```

1.  **Input**: The user types or triggers a command in VS Code.
2.  **Trigger**: The Extension captures the context and sends an IPC message to the Core Engine.
3.  **Process**: The Core Engine aggregates context (recent files, AST data, RAG results), builds a prompt, and calls Ollama.
4.  **Response**: The Core Engine streams the response back to the Extension.
5.  **Result**: The Extension displays the result or inserts code directly into the editor.

---

## ⚖️ Architectural Trade-offs

| Feature | Benefit | Trade-off |
| :--- | :--- | :--- |
| **Split Process** | UI remains snappy; heavy tasks don't block. | Requires robust IPC and synchronization. |
| **Go Core** | Fast, type-safe, great concurrency. | Adds build complexity (Go + Node.js). |
| **Local LLM** | Complete privacy, no usage costs. | Requires local GPU/CPU resources. |

---

> [!NOTE]
> This architecture allows LocalMind to perform complex "agentic" tasks (like scanning the whole repo) without ever causing VS Code to lag or hang.
