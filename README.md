# Atlas

**Local code search and persistent memory for AI coding agents** · Preview

When I return to a project, I want my coding agent to answer two questions quickly. Where does this behavior live? Why did we build it that way?

Atlas pairs a searchable index of the code with engineering notes stored as plain Markdown. The index helps locate the implementation. The notes preserve decisions that are hard to infer from the code alone.

## How an agent gets context

```mermaid
flowchart TD
    A[Local source files] --> B[Code index]
    B --> C[Atlas search]
    D[Markdown notes] --> C
    C --> E[CLI or MCP server]
    E --> F[Coding agent]
```

## An example

Imagine picking up a bug where two customers can book the same appointment.

1. **Find the code.** Ask Atlas for the relevant availability checks and booking logic.
2. **Recover the decision.** Look for a note explaining when a time slot becomes reserved.
3. **Leave context for next time.** Record the rule and the reason for it in Markdown so a future session can retrieve it.

## What runs locally

Atlas indexes C#, Visual Basic, TypeScript and JavaScript. As files change, it updates the index and returns relevant context through a command-line interface or an optional Model Context Protocol (MCP) server.

Indexing and search run without a cloud service, source uploads or an LLM API. The notes stay readable in any text editor.

---

This showcase describes the project. The source code is private.
