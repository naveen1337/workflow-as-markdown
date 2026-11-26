# agent.md

Guidance for AI coding agents working in this repo.

## Core principle

The **AST is the source of truth**. Markdown is a generated view. Never make the Markdown the authority for workflow behavior.

## Layering rules

- `md_workflow/ast/`: grammar only. Pure dataclasses, no LangGraph or I/O imports.
- `md_workflow/validate.py`: all structural checks live here. Do not duplicate them in the renderer or compiler.
- `md_workflow/compile.py`: AST to LangGraph only. Assumes the AST is already validated.
- `md_workflow/render/`: AST to Markdown only. No business logic, no mutation of the AST.
- `md_workflow/parse.py`: optional. Keep it separate so the core works without it.

## Workflow for changes

1. Change the AST or grammar first, then validation, then compile and render.
2. Add or update tests in `tests/` for every grammar or validation change.
3. Regenerate docs in `docs/` if rendering changed: `python -m md_workflow render examples/<name>.py > docs/<name>.md`.
4. Run `pytest`, `ruff check .`, and `mypy src` before reporting done.

## Do

- Keep AST nodes immutable (`frozen=True` dataclasses).
- Raise specific exceptions from validation (e.g. `UnknownEdgeTarget`, `UnreachableNode`) with the node or edge name in the message.
- Keep Markdown output deterministic (stable ordering, no timestamps) so diffs are reviewable.
- Use plain language in rendered output; hide Python internals unless useful.

## Don't

- Don't hand-edit files in `docs/`; they are overwritten.
- Don't add LangGraph imports outside `compile.py`.
- Don't skip validation before compile or render.
- Don't add emojis or decorative formatting to generated Markdown.
