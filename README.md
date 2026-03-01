# MCP Engineering

Production-tested patterns for building effective MCP tool servers. Based on 12+ months of MCP development experience with FastMCP, Pydantic, and JMESPath.

These patterns emerged from building and operating multiple MCP servers consumed by AI agents daily. The focus is on practical decisions that measurably affect agent accuracy, response quality, and token efficiency.

## Patterns

**[MCP Design Patterns](patterns/mcp-design-patterns.md)** — the main document covering:

- **Philosophy** — Consolidate over proliferate, docstrings = agent onboarding, signal over flexibility
- **Tool Design** — Naming conventions, unified list tool, projection, CRUD actions, parameter descriptions
- **Response Design** — Envelope pattern, ID patterns, response formats (TSV, TOON, JSON), token budget
- **Query Engine** — JMESPath with custom search(), type safety pattern, filter → sort → paginate → project pipeline
- **Token Optimization** — 6 measured techniques, -8.9% token reduction across 13 tools
- **Testing** — Unit + contract tests, mandatory schema snapshot tests
- **Anti-Patterns** — Common mistakes and what to do instead

## Stack

`fastmcp`, `pydantic`, `jmespath`, `httpx`

## Workbook

The `workbook/` directory contains raw notes and observations from building MCP servers — the unstructured thinking that eventually became the patterns document.

## Future Plans

- Evaluation framework for measuring tool design quality
- Example implementations
- Agent skill for applying patterns during development

## License

MIT
