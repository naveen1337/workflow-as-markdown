# md_workflow

Build LangGraph workflows as code, and present them as human-friendly Markdown.

Markdown is a **view layer**, not the source of truth. Workflows are defined in Python, parsed into a validated AST, compiled into a LangGraph `StateGraph`, and rendered to Markdown for review.

## Architecture

```
  Python DSL / code
        |
        v
  +-------------+     validate      +-----------------+
  |  AST layer  |  ---------------> | grammar rules   |
  | (nodes,     |                   | (graph checks)  |
  |  edges,     |                   +-----------------+
  |  state)     |
  +-------------+
     |        \
     |         \  render
     v          v
  LangGraph    Markdown
  compile()    (human view)
```

- **AST layer** (`md_workflow/ast/`): the underlying grammar. Defines workflow, node, edge, conditional edge, and state schema as plain Python dataclasses.
- **Validation** (`md_workflow/validate.py`): checks the AST before compilation or rendering (unique node IDs, reachable nodes, a defined entry point, valid edge targets, and so on).
- **Compiler** (`md_workflow/compile.py`): turns a validated AST into a LangGraph `StateGraph`.
- **Renderer** (`md_workflow/render/markdown.py`): generates readable Markdown from the AST (overview, node table, Mermaid diagram, edge list).
- **Parser** (optional, `md_workflow/parse.py`): reads edits back from Markdown where round-tripping is supported.

## Use cases

- **Design review for agent workflows.** Reviewers who do not read Python can review the generated Markdown: what each step does, how it branches, and what state it reads and writes.
- **Living documentation.** Regenerate the docs from code in CI so they never drift from the actual graph.
- **Safe, validated graphs.** Catch broken routing (missing entry point, unreachable nodes, edges to undefined nodes) before a graph is compiled or run.
- **Shared language for teams.** Product, domain experts, and engineers can discuss the same Markdown view while the Python definition stays the single source of truth.
- **Auditable changes.** Deterministic Markdown output makes workflow diffs readable in pull requests.

## Generating Markdown

The generated document includes:

- Workflow name, description, and state schema
- Node table with purpose and inputs/outputs
- Edge list, including conditions in plain language
- Mermaid flowchart for visual review

Generated Markdown should not be hand-edited. Change the Python definition and regenerate.

## Development

Run the test, lint, and type-check tools (`pytest`, `ruff check .`, `mypy src`) before submitting changes.

## Project layout

```
md_workflow/
  ast/            # node, edge, workflow, state dataclasses (grammar)
  validate.py     # structural and semantic checks
  compile.py      # AST -> LangGraph StateGraph
  render/         # AST -> Markdown (and Mermaid)
  parse.py        # optional Markdown -> AST
examples/         # sample workflows
docs/             # generated Markdown views
tests/
```

## Requirements

- Python 3.11+
- `langgraph`
