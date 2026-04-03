# ⚙️ Features Overview

LocalMind provides three distinct tiers of functionality, categorized by how intentionally the user interacts with them.

---

## 1. Passive Features (Always On)

These features operate quietly in the background, assisting the developer without requiring direct commands.

### Inline Code Completion (Ghost Text)
*   **How it works**: As you type, LocalMind fetches context from the surrounding lines and related imports. It queries the local model to predict the next block of code.
*   **UI Integration**: Provided via standard VS Code `inlineCompletionProvider`. Press `<Tab>` to accept.
*   **Performance Note**: Very sensitive to TTFT (Time To First Token). If the local model is busy, completions will cleanly fail out rather than block the editor.

### CodeLens Diagnostics
*   **How it works**: Hovering over complex functions or classes reveals injected links (e.g., "Explain", "Generate Tests").
*   **UI Integration**: Uses the `vscode.languages.registerCodeLensProvider` API.

---

## 2. Interactive Features (Sidebar / Shortcuts)

These are explicit tools triggered by the developer for specific questions.

### The Chat Sidebar
*   **How it works**: A conversational interface where you can ask questions about your codebase. 
*   **Context Magic**: The chat isn't just looking at the file you have open. It automatically scans your recent Git changes, pulls in matching files via Vector Search, and reads the AST graph.
*   **Commands**: Type `/refactor` to select code and get suggestions, or `/explain` to get a breakdown of a confusing loop.

### Quick Fixes (Lightbulbs 💡)
*   **How it works**: When the TS Language Server (or another linter) throws an error, LocalMind injects itself into the VS Code Quick Fix menu ("Fix using LocalMind").
*   **Logic**: Sends the exact error message and the surrounding broken code to the LLM for an immediate structural patch.

---

## 3. Agentic Workflows (Macro Actions)

The highest tier of LocalMind interaction is full task delegation.

### Multi-File Refactoring
*   **How it works**: You define an overarching goal (e.g., "Migrate all our React Class components in `src/components` to functional components"). LocalMind parses the directory, creates a task plan, and executes the changes file by file.

### Automated Testing Generation
*   **How it works**: Given a feature module, the Agentic loop will write a failing test, write the code to pass the test, verify it structurally, and commit the changes.

> [!CAUTION]
> Agentic workflows must **always** be explicitly approved by the developer before executing destructive actions or writing to disk. The `AgentProvider` UI is built using isolation checkpoints to allow easy rollbacks.
