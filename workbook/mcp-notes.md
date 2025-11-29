# MCP Tool Design — Working Notes

Notes from building MCP servers with FastMCP. Things I keep running into, patterns that work, mistakes I keep making.

## Tool Naming

Prefix tools by the service they belong to: `<service>_<action>_<resource>`.

```
github_search_repos(query)    # Clear ownership
jira_search_issues(query)     # Clear ownership
search(query)                 # Which service? Ambiguous
```

When you have multiple MCP servers, agents need to know which service a tool talks to. Encoding it in the name removes all ambiguity.

## Consolidation Principle

One flexible tool beats three overlapping ones. A single `list_issues(filter_expr, sort_by, limit)` replaces separate list/search/filter tools.

The more tools you expose, the harder the agent has to work to pick the right one. Fewer tools with clear parameters = better tool selection accuracy.

JMESPath works well as a filter language — agents already know it, and you can do text search with a custom `search()` function: `search(@, 'login bug')`.

## Error Design

Always include recovery hints in errors:

```python
# Bad — agent doesn't know what to do next
raise ValueError("Invalid ID")

# Good — agent can self-correct
raise ValueError(f"Invalid ID format: {id}. Expected gh_xxxxxxxx from search results.")
```

## Parameter Descriptions

FastMCP builds per-parameter JSON schema via Pydantic's `Field()`. With no args, parameters only get type + default — no `"description"`. That's fine for self-documenting params.

**Describe** when the description adds real info beyond name + type:
- `filter_expr` — agent needs to know the filter language (JMESPath)
- `sort_by` — "prefix - for desc" is non-obvious
- `depth` — "1=top, 2=sub, None=all"

**Skip** when name + type + context suffice:
- `limit`, `offset` — universal pagination
- `query` — plain search term
- `issue_id` — obvious from name + int type

Docstrings should be one-liner + available fields list. Drop articles and filler: "Search issues." not "Search issues by name."

## CRUD Patterns

```
get_<resource>(id)        # Read one
list_<resource>(...)      # Read many (with filter/sort/pagination)
add_<resource>(...)       # Create
remove_<resource>(id)     # Delete
<action>_<resource>(id)   # State change (pause, resume)
```

For external APIs you don't control: `search_<service>(query, ...)`

## Response Envelope

Wrap list responses in an envelope with pagination info:

```python
class ResourceList(BaseModel):
    items: list[Resource]
    total: int       # Total after filtering
    offset: int
    has_more: bool
    hint: str | None # "Folders found. Increase depth to see files."
```

## ID Patterns

- Multi-source: prefix indicates origin (`gh_`, `jira_`)
- Single source: native IDs are fine

## Response Format Bloat

JSON responses for collections feel wasteful. A list of 50 items with repeated field names... that's a lot of tokens for structure alone. Need to think about alternatives.

## Open Questions

- Is there a threshold where tool count hurts more than it helps? Literature says yes ("Less is More", ArXiv 2411.15399) but what's the practical limit?
- How to handle hierarchical data (file trees, nested categories) without dumping everything?
- Schema size vs. agent performance — Anthropic's "Writing effective tools" guide and "Code execution with MCP" both emphasize conciseness, but where's the line?

## References

- [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) — Anthropic, Sep 2025
- [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) — Anthropic, Nov 2025
- [MCP Specification 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25)
- [Less is More (ArXiv 2411.15399)](https://arxiv.org/abs/2411.15399) — tool selection accuracy vs tool count
