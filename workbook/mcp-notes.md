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

### TSV for Flat Collections

For items where all fields are scalars (no nested objects), TSV is dramatically more compact than JSON arrays. No quoting needed when field values don't contain tabs (issue titles have commas but not tabs). Rough estimate: ~50% fewer tokens than JSON for tabular data.

Could wrap in an envelope:

```python
class TsvList(BaseModel):
    data: str      # TSV: header row + data rows
    total: int
    offset: int
    has_more: bool
```

### TOON Format

Found [TOON format](https://toonformat.dev) (spec released Nov 24, 2025) — interesting alternative for nested data. Claims 30-60% fewer tokens than JSON for uniform arrays. Has a Python library (`python-toon`). Could work well for collection items that have nested fields (lists, dicts).

Need to evaluate: when is TOON better than JSON? Probably for uniform arrays with nested fields. For deeply non-uniform data, JSON might still win.

### Decision Framework

Thinking about a decision tree:
1. Flat items (all scalar fields) → TSV
2. Nested but uniform items → evaluate TOON vs JSON
3. Deeply non-uniform / heavily nested → JSON

Single-item responses (get, add, mutations) → JSON always (default Pydantic serialization).

## Query/Filter Pattern

Instead of building separate filter parameters per tool, use JMESPath as a unified query language across all list tools. Agents already understand it, and one `filter_expr` param replaces multiple bespoke filters.

The pipeline should be: **Filter → Sort → Paginate → Project**

"Project" = selective field return via a `fields` param. Return only requested fields to cut response size.

```python
@mcp.tool
async def list_<resource>(
    filter_expr: str | None = None,  # JMESPath filter
    fields: list[str] | None = None, # Projection
    sort_by: str | None = None,
    limit: int = 50,
    offset: int = 0,
) -> ResourceList:
```

This is better than `list_resources()` + `search_resources(query)` + `filter_resources(expr)` — three tools doing what one can do.

SEP-1576 discusses token bloat in MCP schemas — the more tools, the more schema tokens. Another reason to consolidate.

## Hierarchical Data

Use `depth` parameter for folder aggregation:

```
depth=1: Top-level only → [FolderEntry("src", file_count=42)]
depth=2: One level deeper → [FolderEntry("src/components"), ...]
depth=None: Flat list of all files
```

This answers my open question about handling file trees without dumping everything.

## Open Questions

- Is there a threshold where tool count hurts more than it helps? Literature says yes ("Less is More", ArXiv 2411.15399) but what's the practical limit?
- Schema size vs. agent performance — Anthropic's "Writing effective tools" guide and "Code execution with MCP" both emphasize conciseness, but where's the line?
- NLT paper (ArXiv 2510.14453) suggests natural language tool definitions can match structured schemas — implications for description optimization?
- How much do parameter descriptions actually cost in tokens? Should measure this.

## References

- [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) — Anthropic, Sep 2025
- [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) — Anthropic, Nov 2025
- [MCP Specification 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25)
- [Less is More (ArXiv 2411.15399)](https://arxiv.org/abs/2411.15399) — tool selection accuracy vs tool count
- [SEP-1576: Token Bloat in MCP](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1576)
- [NLT: Natural Language Tools (ArXiv 2510.14453)](https://arxiv.org/abs/2510.14453)
- [TOON Format Spec](https://toonformat.dev/reference/spec.html) — v3.0, Nov 24 2025
