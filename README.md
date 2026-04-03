# 📘 LocalMind Concept Book: Mastering the System

Welcome to the **LocalMind Concept Book**. This "living document" is designed to guide new developers and testers through the inner workings of LocalMind, from its core orchestration to its integrated agentic workflows.

---

## 🗺️ Table of Contents

### 1. [The Vision & Architecture](./ch01_vision_and_architecture.md)
*   Why the split-process design?
*   VS Code Extension (UI) vs. Go Core (Engine)
*   High-level data flow and user interaction.

### 2. [The Core Engine (Go) Deep Dive](./ch02_core_engine_deep_dive.md)
*   The Go runtime: concurrency and performance.
*   Internal package breakdown: `orchestrator`, `agent`, `ast`, and `memory`.
*   Ollama integration and latency management.

### 3. [Context & Repository Memory](./ch03_context_and_memory.md)
*   **Context Budgeting (`ctxbuilder`)**: Handling token limits efficiently.
*   **Structured Repo Memory (SRM)**: AST-based parsing (Tree-sitter) vs. Semantic search.
*   Integrated RAG via SQLite and Embeddings.

### 4. [Agentic Orchestration](./ch04_agentic_workflows.md)
*   How the `orchestrator` manages multi-step tasks.
*   The `agent` engine: Planning, execution, and verification loops.
*   Task routing and cancellation.

### 5. [The VS Code Extension & UI](./ch05_extension_and_ui.md)
*   TypeScript/VS Code API integration.
*   Custom UI components and view providers.
*   Client-side state management.

### 6. [System Communication: IPC](./ch06_communication_ipc.md)
*   The JSON-RPC/STDIO Pipe protocol.
*   Length-prefixed messages and serialization.
*   Ensuring type safety between TS and Go.

### 7. [Developer & Tester Guide](./ch07_dev_and_test.md)
*   Build pipelines and development workflows.
*   Testing strategies: Golden Tests, Benchmarking, and IPC Sanity.
*   Contributing to the project.

---

> [!TIP]
> This book is best read in order, but you can jump into any specific chapter if you are looking for technical details on a particular component.
