# 🌟 Getting Started with LocalMind

Welcome to the LocalMind team! We're thrilled to have you here. This guide serves as your entry point into understanding what LocalMind is and how to get productive quickly.

## What is LocalMind?

LocalMind is an **autonomous, privacy-first AI coding assistant** that runs entirely on your local machine.

Unlike cloud-based tools (like GitHub Copilot or ChatGPT), LocalMind never sends your code to a remote server. It integrates directly into your VS Code editor and communicates with an underlying local LLM runtime (like **Ollama**).

### Core Philosophies

1.  **Privacy First**: No telemetry or code exfiltration.
2.  **Ultra-Low Latency**: The editor should never lag, regardless of what the AI is doing in the background.
3.  **Agentic Capabilities**: It's more than autocomplete. LocalMind can run multi-step tasks, scan the entire repository's architecture, and self-correct based on lint errors.

## Newbie Quick Start Checklist

Before diving into the code, ensure you've done the following:

- [ ] **Read the Architecture Overview**: Check out `02_Architecture/vision_and_architecture.md` to understand the Go/TypeScript split.
- [ ] **Review the Project Rules**: Familiarize yourself with `07_Guidelines/project_rules.md` to understand our coding standards.
- [ ] **Set up your Environment**: Follow the steps in `local_development_setup.md` to get the compilers running.
- [ ] **Understand the Code Map**: Read `repository_structure.md` to know where things live.

## High-Level Data Flow

As a developer, you need to understand the main loop of how a request is handled:
1.  **Trigger**: The user presses a hotkey or types in the VS Code Editor (handled in the `extension` TS codebase).
2.  **IPC Message**: A JSON-RPC message is sent via standard pipes to the core background process.
3.  **Context Construction**: The Go Core Engine scans the active file, runs AST tree-sitter analysis, and queries the local SQLite memory store.
4.  **LLM Call**: Go constructs the prompt and sends it to the Ollama runtime.
5.  **Streaming**: The response streams backwards through Go, through the JSON-RPC pipe, and directly into the VS Code Editor UI.

---

> [!TIP]
> **Need help?** Don't hesitate to reach out to the core maintainers. Our codebase moves fast, and we prefer you ask a question rather than getting stuck for hours!
