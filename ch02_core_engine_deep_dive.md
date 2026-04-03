# 🛠️ Ch 02: Core Engine (Go) Deep Dive

The **Go Core Engine** is a high-performance orchestration service that manages all the complex "agentic" logic and data processing for LocalMind.

---

## 🏛️ Project Layout

Following standard Go conventions, the Core Engine's code is divided into three main locations:

### 1. `cmd/localmind/`
*   **Purpose**: The entry point for the compiled binary.
*   **Logic**: Bootstrapping, command-line flag parsing, and initializing the IPC server.

### 2. `internal/`
This is where the actual logic lives. It contains several sub-packages:

| Package | Responsibility |
| :--- | :--- |
| **`orchestrator`** | Manages high-level task routing, latency control, and cancellation. |
| **`agent`** | The logic for planning and executing multi-step agentic workflows. |
| **`ctxbuilder`** | Handles context budgeting and token limits. |
| **`ast`** | Uses **Tree-sitter** to parse project files and extract structural information. |
| **`memory`** | Structured repository memory for long-term project knowledge. |
| **`rag`** | Integrated RAG (Retrieval-Augmented Generation) using SQLite and embeddings. |
| **`ipc`** | Handles protocol serialization (length-prefixed JSON-RPC). |
| **`ollama`** | Client for the Ollama runtime (managing models and requests). |

### 3. `pkg/`
*   **Purpose**: Contains code intended to be exported or shared with other tools.
*   **Contents**: Typically standard protocols and shared data models used across different Go packages.

---

## ⚡ Concurrency & Performance

One of the main reasons for using Go is its powerful concurrency model (**Goroutines** and **Channels**). This allows the Core Engine to:
1.  **Stream Responses**: Results from Ollama are streamed back to the extension in real-time.
2.  **Parallel Tasks**: Simultaneously scan files for AST data, perform RAG searches, and wait for model generations.
3.  **Cancellation Support**: Using `context.Context` to instantly stop any pending work (e.g., if the user keeps typing).

---

## 🔍 The Tree-Sitter Integration (`internal/ast`)

Traditional search tools are purely textural. LocalMind uses **Tree-Sitter** (the same engine used by VS Code and Atom) to:
*   Identify function declarations, imports, and class structures.
*   Build a "structural map" of the codebase.
*   Retrieve only the *relevant parts* of a file to reduce token usage.

---

## ⚙️ Building & Running

To build the core engine:
```bash
cd localmind/packages/core
go build -o bin/localmind ./cmd/localmind
```

You can run it manually in a terminal to see its status logs:
```bash
./bin/localmind --debug
```

---

> [!IMPORTANT]
> The Core Engine is intended to be spawned by the VS Code extension. While it *can* run standalone for debugging, most of its power comes from the tight integration with the extension's live editor state.
