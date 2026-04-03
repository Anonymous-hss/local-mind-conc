# 🗺️ Repository Map & Structure

The LocalMind repository is a monorepo containing multiple interconnected packages. Understanding where code lives is crucial to making changes confidently.

## Monorepo Layout

At the root of the project, the primary code logic is nested inside `localmind/packages/`.

```
localmind/
├── packages/
│   ├── core/         # The Go Backend Engine
│   └── extension/    # The VS Code TypeScript UI
├── shared/           # Cross-language resources (e.g., protocol schemas)
├── Docs/             # Archived early design documentation
├── scripts/          # CI/CD and utility shell scripts
├── PROJECT_RULES.md  # Core engineering principles
└── GSD-STYLE.md      # Style guidelines
```

---

## The `core` Package (Go)
This is where the heavy lifting occurs. The Go engine handles text parsing, machine learning inference via Ollama, and agentic loop execution.

**Path**: `localmind/packages/core/`

| Directory | Purpose |
| :--- | :--- |
| `cmd/localmind/` | The `main()` entrypoint. This builds the final binary. |
| `internal/orchestrator/` | High-level traffic control. Manages timeouts, routing, and context cancellation. |
| `internal/agent/` | The brains of the operation. Contains `planner.go`, `executor.go`, and `critic.go` for multi-step agent workflows. |
| `internal/ctxbuilder/` | Context budgeting. Ensures we don't send too many tokens to the LLM by prioritizing recent git changes, cursor location, and imported files. |
| `internal/ast/` | Tree-sitter integration. Parses `.ts`, `.go`, etc., into structured graphs to understand project architecture. |
| `internal/rag/` | Local embeddings and vector search via SQLite. |

---

## The `extension` Package (TypeScript)
This is the front-end that runs inside VS Code's extension host process.

**Path**: `localmind/packages/extension/`

| Directory | Purpose |
| :--- | :--- |
| `src/extension.ts` | The VS Code extension initialization block. Registers commands. |
| `src/core/client.ts` | The IPC layer. This file safely spawns the Go binary as a child process and handles standard I/O communication. |
| `src/providers/` | All UI elements. Includes `sidebar.ts` (Chat panel), `dashboard.ts` (Analytics), and `completion.ts` (Ghost text). |

---

## Shared Protocol (`shared/`)
Because we have a TypeScript client and a Go server, we use a rigid JSON-RPC schema defined in `shared/protocol`. If you add a new feature that requires UI-to-Core communication, you **must** update the schemas in this folder first, then regenerate the TS and Go definitions.

## Summary

When tracking down a bug, use this heuristic:
*   **Is the UI freezing or rendering poorly?** Check the `extension` package.
*   **Is the response too slow, looping endlessly, or hallucinating bad data?** Check the `core` package (specifically `agent` or `ctxbuilder`).
