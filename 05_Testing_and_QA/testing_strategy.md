# 🔬 Testing Strategy & QA

LocalMind is a complex distributed system spanning two different architectures (Node.js and Go), communicating with an external LLM (Ollama). 

Our testing strategy must be robust to catch regressions across all of these boundaries.

## 1. Unit Tests (The Foundation)

Unit tests run instantly and do not require Ollama to be running. They should mock out all file system and LLM dependencies.

### Go Core Unit Tests
*   **Location**: Beside every `.go` file (e.g., `planner_test.go`).
*   **Run command**: `go test ./internal/...`
*   **Focus**: Tree-sitter parsing logic, context token math, pure function routing.

### TypeScript Extension Unit Tests
*   **Location**: `localmind/packages/extension/test/suite/`
*   **Run command**: `npm run test`
*   **Focus**: Testing the UI commands, ensuring VS Code APIs are called securely, state serialization.

---

## 2. IPC Sanity Testing (The Boundary)

Because we use a rigid length-prefixed JSON protocol over standard I/O pipes, we must ensure both sides format data correctly.

*   `ipc_smoke_test.go` spins up a mock pipe and fires randomized JSON requests to ensure the schema parsers don't panic or drop characters under load.
*   The TS client has a similar test that spawns a dummy echo server to ensure promises resolve or timeout correctly.

---

## 3. Integration Tests (The Pipeline)

Integration tests do not mock the file system. They spin up a real SQLite database or test reading real files.

### End-to-End (E2E) Flow
Located in `localmind/packages/core/test/integration/`.
These test the full loop: `Extension -> IPC -> Go Orchestrator -> File Parsing -> Context Assembly -> Mock LLM Response`.

We use a simulated LLM endpoint (a lightweight HTTP server that echoes specific patterns back) rather than calling Ollama to keep CI fast.

---

## 4. Golden Tests & LLM Evals (The Brain)

Standard boolean assertions (`assert.Equal`) don't work for non-deterministic AI outputs. If you change the internal agent prompt, how do you know you didn't break its ability to write React components?

**We use "Golden Tests".**
1.  A script sends a standardized prompt to LocalMind (e.g., *"Refactor `user.ts` to use generic types"*).
2.  LocalMind connects to the local Ollama instance (This test *does* require Ollama running with a fixed seed).
3.  The output code is compared structurally to a "Golden" output file that the core team has vetted.
4.  If the AST similarities drop below 95%, the test fails, indicating a regression in our prompt engineering or context payload.

## How to QA a new Feature

1.  Write a unit test for the Go logic.
2.  Ensure you updated `shared/protocol` if you added a new IPC message.
3.  Test it live inside the VS Code debugger (F5).
4.  Submit a PR, and CI will automatically run the Unit, IPC, and Integration suites.

> [!IMPORTANT]
> Golden tests are too slow for GitHub Actions CI on every commit. They are run nightly on a dedicated GPU server. If your PR breaks a Golden test, a maintainer will ping you the next morning!
