# 🎨 Ch 05: Extension & UI

The VS Code Extension is the front-end for the LocalMind system, providing an intuitive, data-packed UI without blocking the editor.

---

## 🏗️ UI Architecture

The extension uses several different types of VS Code integration points:

### 1. Main Dashboard (`dashboard.ts`)
*   **Role**: Control Center.
*   **Interface**: A full-page Webview that displays detailed metrics on project health, agentic status, and repository memory.
*   **Why?**: To provide a rich, interactive experience that isn't possible in a sidebar.

### 2. Sidebar View (`sidebar.ts`)
*   **Role**: Quick Access & Chat.
*   **Interface**: The "standard" LocalMind view on the left-hand rail. Perfect for quick questions and checking the local model's status.

### 3. Inline Completions (`completion.ts`)
*   **Role**: Ghost Text.
*   **Interface**: Directly in the editor as you type. It communicates with the Go Core to provide structural, context-aware code suggestions.

### 4. CodeLens (`codelens.ts`)
*   **Role**: Contextual Actions.
*   **Interface**: Interactive links (e.g., "Analyze Complexity", "Suggest Test") that appear above functions and classes.

---

## 🧠 Memory View (`memory.ts`)

Understanding *why* a model gave a certain answer is critical. The **Memory View** allows you to see:
*   What files are currently in the **Context Budget**.
*   The results of recent **RAG Retrieval** searches.
*   A structural map of the project generated from the tree-sitter parser.

---

## ⚡ Non-Blocking Design

One of LocalMind's core design principles is that **the editor must never lag**. This is why:
1.  **Async IPC**: All communication with the Core Engine is asynchronous.
2.  **Webview Isolation**: Heavy UI rendering happens in isolated webview processes.
3.  **Core Offloading**: All complex calculations (like calculating context or running embeddings) happen in the background Go Core.

---

## 🛠️ Key Providers Summary

| Provider | Purpose | File |
| :--- | :--- | :--- |
| **`AgentProvider`** | Manages the UI state for multi-step agent tasks. | `agent.ts` |
| **`SidebarProvider`** | Standard chat-based interactions. | `sidebar.ts` |
| **`CompletionProvider`** | Logic for `inlineCompletion` triggers. | `completion.ts` |
| **`DashboardProvider`** | Renders the project-wide analytics dashboard. | `dashboard.ts` |

---

> [!NOTE]
> The extension is written in TypeScript and compiled with Webpack to ensure the final `.vsix` is small and fast.
