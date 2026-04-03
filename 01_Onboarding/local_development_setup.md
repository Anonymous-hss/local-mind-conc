# 💻 Local Development Setup

To contribute to LocalMind, you must set up environments for both Go and TypeScript, and install an LLM runtime.

## 1. Prerequisites

You must have the following installed on your machine:
*   [Node.js](https://nodejs.org/) (v18 or higher)
*   [Go](https://go.dev/doc/install) (v1.21 or higher)
*   [Ollama](https://ollama.com/) (Must be active and running on `localhost:11434`)
*   [VS Code](https://code.visualstudio.com/)

**Ensure Ollama is running and has a model pulled:**
```bash
ollama run gemma2:2b
```
*(We use `gemma2:2b` or `qwen2.5-coder` as standard local testing models, though it is configurable).*

---

## 2. Setting up the TypeScript Extension

Open a terminal at the root of the project.

```bash
cd localmind/packages/extension
npm install
npm run compile
```

This will download down UI dependencies (like webview parsers and language server clients).

---

## 3. Setting up the Go Core Engine

Open a second terminal.

```bash
cd localmind/packages/core
go mod download
```

Validate that the core engine can build:
```bash
go build -o bin/localmind ./cmd/localmind
```

---

## 4. Running the Debugger (The Recommended Way)

The easiest way to work on both environments simultaneously is to use the provided VS Code launch configurations.

1.  Open the workspace in VS Code at the `localmind/` directory level.
2.  Go to the **Run and Debug** panel (Ctrl+Shift+D).
3.  Select the **"Run Extension & Core"** configuration from the dropdown.
4.  Press **F5**.

### What happens when you press F5?
1.  VS Code compiles your TypeScript changes via a pre-launch task.
2.  It opens a new "Extension Development Host" VS Code window.
3.  Inside that new window, LocalMind automatically activates.
4.  Since it detects it is running in "Development Mode", the TS `client.ts` will **not** use the compiled Go binary. Instead, it runs `go run ./cmd/localmind` internally using your active source code.

This means you can edit Go or TypeScript code, simply reload the inner Development window (Ctrl+R), and both environments will refresh instantly.

---

## 5. Troubleshooting the Setup

*   **"Ollama Connection Refused"**: Check your system tray to ensure Ollama is actually running in the background. Check `http://127.0.0.1:11434/` in your browser.
*   **"IPC Mismatch Error"**: If you modified the Protocol schemas in `shared/`, you must regenerate them and restart the entire debugging session.
*   **Tree-Sitter CGO Errors**: The AST parser uses C bindings. On Windows, you might need MSYS2 or MinGW installed. On Mac, ensure Xcode tools (`xcode-select --install`) are present.
