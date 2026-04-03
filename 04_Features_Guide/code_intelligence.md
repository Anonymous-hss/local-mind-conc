# 🧠 Code Intelligence & AST Parsing

To provide high-quality completions, LocalMind cannot just look at plain text; it needs to understand the structure of the code. "Where does this function end?" "What classes does this file export?". 

We achieve this structural understanding using **Tree-sitter**.

## What is Tree-sitter?

Tree-sitter is a parser generator tool and an incremental parsing library. It can build a concrete syntax tree for a source file and efficiently update the syntax tree as the source file is edited.

In LocalMind, it lives entirely within the Go Engine (`internal/ast`).

## How LocalMind Uses the AST

### 1. Context Trimming (The "Chunker")
When the UI asks for autocomplete, sending the entire 2000-line file would waste precious Ollama tokens. 
Instead, the AST parser analyzes the cursor position. If the cursor is inside `function calculateTax()`, the AST extracts *only* that function block and sends it to the LLM, discarding unrelated functions below it.

### 2. Dependency Resolution
By walking the AST, LocalMind identifies `import` and `require` statements.
*   If `fileA.ts` imports `UserService` from `fileB.ts`, the AST detects this.
*   The Go engine quietly opens `fileB.ts`, parses it, extracts the `UserService` class signature, and invisible injects it into the LLM's prompt. 
*   **Result**: The LLM knows exactly what methods `UserService` has, preventing hallucinations.

---

## Technical Flow (`internal/ast`)

1.  **File Modification Event**: Extension detects a file change and sends it via IPC to Go.
2.  **Incremental Parse**: Tree-sitter patches the existing syntax tree (fast, O(log N) time).
3.  **Graph Update**: The internal dependency graph is updated.
4.  **Ready**: Core is ready for a highly accurate completion or chat prompt.

> [!WARNING]
> Because Tree-sitter relies on CGO bindings, developers compiling the Core Engine natively on Windows must ensure they have `gcc` (via MinGW or MSYS2) available in their path.
