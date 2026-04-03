# 📘 LocalMind Developer Wiki & Concept Book

Welcome to the **LocalMind Knowledge Base**. This repository serves as the single source of truth for anyone developing, testing, or auditing LocalMind.

It is structured to guide a new developer from installation to advanced architecture, while archiving our original design specifications and strict coding guidelines.

---

## 🗺️ Table of Contents

### 🚀 1. Onboarding (Start Here!)
New to the project? Read these first to get your development environment running.
*   [Getting Started Overview](./01_Onboarding/getting_started.md)
*   [Repository Map & Structure](./01_Onboarding/repository_structure.md)
*   [Local Development & VS Code Setup](./01_Onboarding/local_development_setup.md)

### 🏗️ 2. Architecture
The structural design of the split-process system.
*   [Vision & Core Architecture](./02_Architecture/vision_and_architecture.md)
*   [Go Core Engine Deep Dive](./02_Architecture/core_engine_deep_dive.md)
*   [VS Code Extension (TypeScript) & UI](./02_Architecture/extension_and_ui.md)
*   [System Communication (IPC) Protocol](./02_Architecture/communication_ipc.md)

### 🧠 3. Core Concepts
Deep dives into the internal algorithms.
*   [Context Assembly & Memory](./03_Core_Concepts/context_and_memory.md)
*   [Agentic Orchestration & Planners](./03_Core_Concepts/agentic_workflows.md)

### ⚙️ 4. Features Guide
A complete breakdown of what LocalMind actually does and how the features work.
*   [Features Overview (Inline completions, Quick fixes, Sidebar)](./04_Features_Guide/features_overview.md)
*   [Code Intelligence (Tree-sitter AST)](./04_Features_Guide/code_intelligence.md)
*   [Local Context Retrieval (SQlite RAG)](./04_Features_Guide/local_rag.md)

### 🔬 5. Testing & QA
How to verify your changes won't break the system.
*   [Testing Strategy (Unit, IPC, Golden Tests)](./05_Testing_and_QA/testing_strategy.md)
*   [Operational Runbook](./05_Testing_and_QA/runbook.md)

### 📜 6. Original Specifications
Archived, foundational documents from the project's inception.
*   [PDR (Product Definition Document)](./06_Original_Specs/PDR.md)
*   [Tech Requirements](./06_Original_Specs/Tech_Req.md)
*   [Development Plan](./06_Original_Specs/Dev_Plan.md)

### 🚦 7. Guidelines & Playbooks
The rules you must adhere to when writing code or adding models.
*   [Project Rules](./07_Guidelines/project_rules.md)
*   [Code Style Guide](./07_Guidelines/code_style.md)
*   [Model Selection Playbook](./07_Guidelines/model_selection.md)
*   [Token Optimization Guide](./07_Guidelines/token_optimization.md)

---

> [!NOTE]
> This is a living repository. When you add a new feature or change a core architectural decision in the main `local-mind` repository, you are expected to submit a corresponding PR to update this Concept Book.
