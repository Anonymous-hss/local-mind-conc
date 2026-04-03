# 🤖 Ch 04: Agentic Orchestration

LocalMind doesn't just "chat"—it acts. This is achieved through a sophisticated **Agentic Engine** located in `internal/agent`.

---

## 🛠️ The Agentic Loop

The LocalMind Agent works in a cyclic process to solve complex code tasks. This loop ensures that the final result is reliable and well-integrated.

### 1. Planning (`planner.go`)
*   **Role**: The Architect.
*   **Logic**: Breaks down the user's request into a series of achievable sub-tasks. It analyzes the context and decides what to do step-by-step.

### 2. Execution (`executor.go`)
*   **Role**: The Developer.
*   **Logic**: Actually carries out the sub-tasks, whether that's modifying files or fetching more information.

### 3. Critique (`critic.go`)
*   **Role**: The Senior Reviewer.
*   **Logic**: Analyzes the proposed code changes for bugs, style consistency, and architectural "smells". If the critic finds an issue, it sends instructions back to the executor.

### 4. Scoring & Feedback (`scorer.go`)
*   **Role**: The Quality Assurance.
*   **Logic**: Evaluates the results of the execution against original requirements.

---

## 🛡️ Self-Healing & Safety

Agentic systems can sometimes go off-track. LocalMind includes built-in safety mechanisms:

| Feature | File | Purpose |
| :--- | :--- | :--- |
| **Recovery** | `recovery.go` | Detects when a task has failed or stalled, and attempts to recover or restart the plan from a safe point. |
| **Rollback** | `rollback.go` | If a task causes a critical error or is rejected by the user, the system can automatically undo its changes. |
| **Hardening** | `hardening.go` | Strengthens the system against common "loops" where the model might repeat itself or get stuck. |

---

## 📜 Task History (`task_history.go`)

Every action taken by the agent is logged in its **Task History**. This allows the user to:
1.  **Audit Work**: See exactly how the system arrived at a solution.
2.  **Restore Context**: Resume a long-running plan later.
3.  **Learn**: The core engine uses history to avoid repeating previous mistakes within the same session.

---

> [!CAUTION]
> While the Agent is powerful, it is designed to work *with* you, not instead of you. Always review the final plan before approving a full-repo execution.
