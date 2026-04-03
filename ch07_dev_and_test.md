# 🧪 Ch 07: Developer & Tester Guide

This chapter provides instructions for building, running, and testing LocalMind.

---

## 🏗️ Build Pipelines

LocalMind requires both a **Go** and a **Node.js** environment for development.

### 1. Building the Go Core Engine
The Core Engine is compiled into a standalone binary.

```bash
cd localmind/packages/core
go build -o bin/localmind ./cmd/localmind
```

### 2. Building the VS Code Extension (TS)
The extension is built into a VS Code package (`.vsix`).

```bash
cd localmind/packages/extension
npm install
npm run compile
```

---

## 🧪 Testing Strategies

A project with multi-process communication requires multiple testing layers to ensure quality.

### 1. Unit Tests (Fast & Reliable)
The most important layer for the Core Engine's internal logic.
*   **Go**: `go test ./internal/...`
*   **TS**: `npm test` in the extension directory.

### 2. IPC Sanity Tests
These tests ensure that the TypeScript client can talk to the Go binary and that the JSON serialization is correct.
*   See `localmind/packages/core/ipc_smoke_test.go`.

### 3. Integration Tests
Testing the full flow from a simulated editor action to an Ollama response.
*   Located in `localmind/packages/core/test/integration/`.

### 4. Golden Tests
For "agentic" features, we use "Golden Tests," where we compare the output of the model against a "Golden" (known good) result.

---

## 📊 Benchmarking

Because LocalMind runs LLMs locally, performance is key. We benchmark:
1.  **Context Construction Time**: How long it takes to scan the AST and build a context budget.
2.  **Streaming Latency**: The "Time to First Token" (TTFT).
3.  **Mem usage**: Ensuring the Go and TS processes don't consume too much RAM.

---

## 🤝 Contributing

When contributing to LocalMind:
*   **Documentation**: Ensure any new architectural changes are added to this Concept Book!
*   **Safety**: If you are modifying the `agent` logic, always include a `rollback` test case.
*   **Performance**: If your change increases the context size, provide evidence that it doesn't cause unreasonable latency for the user.

---

> [!TIP]
> Use the VS Code "Run and Debug" (F5) profile while editing the extension. It will automatically recompile your TypeScript changes and reload the host window.
