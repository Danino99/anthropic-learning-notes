# Module 1: What is Claude Code?


## 1. Defining Coding Assistants
![Assistant diagram](assets/Assistant-diagram.png)

**Coding Assistant** := A specialized tool that leverages Large Language Models (LLMs) to automate development tasks.

### Core Workflow:
* **Task Reception**: Receives an objective (e.g., "Fix this bug").
* **Context Gathering**: The model reads local files to understand the codebase.
* **Planning**: Formulates a step-by-step solution.
* **Action**: Executes the plan by updating files or running tests.

### The Tool Use System

![Claude code tools](assets/Claude-code-tools.png)

Since LLMs only process text, they cannot interact with a computer directly. Claude Code uses a **Tool Use System**:
* **Request** -> Assistant provides instructions for actions (e.g., `read_file: filename`).
* **Execution** -> The terminal assistant performs the actual command.
* **Feedback** -> Results are sent back to the model to refine the next response.

![Tool use](assets/Tool-use.png)

---

## 2. The Claude Advantage
Claude Models stand out due to specific technical strengths:
* **Superior Tool Reasoning**: High accuracy in combining complex functions.
* **Extensibility**: Easily integrated with new toolsets (MCP servers).
* **Local Security**: Performs code searches locally instead of indexing on external servers.

---

## 3. Claude Code in Action (Use Cases)

### A. Performance Optimization
* **Demo**: Analyzed the *Chalk* JS library.
* **Workflow**: Benchmarking -> Profiling -> Identifying bottlenecks -> Implementation.
* **Result**: 3.9x throughput improvement.

### B. Autonomous Data Analysis
* **Workflow**: Claude interacts with Jupyter Notebooks (`.ipynb`) to analyze CSV data.
* **Capabilities**: Executes cells iteratively and adjusts analysis based on results.

### C. UI Styling using MCP Server
* **Example**: UI app improvement.
* **Workflow**: Give Claude Code a new set of tools provided by Playright MCP Servers.
* **Result**: Allow Claude to directly open and control a browser.

### D. Infrastructure & Security
* **Example**: Terraform review for AWS.
* **Detection**: Automatically identified PII (Personally Identifiable Information) exposure risks in Lambda outputs.

---
*Notes by Danqz - 2026*