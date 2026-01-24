# MCP Design Patterns

Patterns for building effective MCP tools. Based on 12+ months of production experience with FastMCP and [Anthropic's tool design guidance](https://www.anthropic.com/engineering/writing-tools-for-agents).

These patterns emerged from building multiple MCP servers that handle project management, code search, and issue tracking — all consumed by AI agents in daily use. The focus is on practical decisions that affect agent accuracy and response quality.

## Stack

`fastmcp`, `pydantic`, `jmespath`, `httpx`

## Philosophy

1. **Consolidate over proliferate** — One flexible tool beats three overlapping ones
2. **Docstrings = agent onboarding** — Treat descriptions like docs for new team members
3. **Signal over flexibility** — Return human-readable values, not raw IDs

## Tool Design

### Naming

Prefix tools by service: `<service>_<action>_<resource>`

```
github_search_repos(query)    # Clear ownership
jira_search_issues(query)     # Clear ownership
search(query)                 # Which service?
```

### Unified List Tool

Combine list/search/filter into one tool with JMESPath:

```python
@mcp.tool
async def list_<resource>(
    filter_expr: Annotated[str | None, Field(description="JMESPath filter. Examples: ...")] = None,
    sort_by: Annotated[str | None, Field(description="Field to sort by, prefix - for desc")] = None,
    limit: Annotated[int, Field()] = 50,
    offset: Annotated[int, Field()] = 0,
) -> ResourceList:
```

Filter examples: `search(@, 'query')`, `status=='active'`, `progress >= \`50\``

**NOT:** `list_resources()` + `search_resources(query)` + `filter_resources(expr)`

### Projection

Add `fields` param for selective field return:

```python
@mcp.tool
async def list_<resource>(
    filter_expr: Annotated[str | None, Field(description="JMESPath filter; search(@, 'text') for text search")] = None,
    fields: Annotated[list[str] | None, Field(description="Fields to project from results (id always included)")] = None,
    ...
) -> ResourceList:
```

- `fields=None` → returns models as-is
- `fields=["name", "status"]` → returns dicts with only those fields
- `id`/`index` always included (for subsequent operations)

**Key pattern:** Projection happens at the end, after all filtering/sorting:

```python
filtered = apply_query(items, filter_expr, sort_by)  # Returns models
paginated, total, has_more = paginate(filtered, limit, offset)
result = project(paginated, fields)  # Dicts only if fields specified
```

Field recommendations go in `Field(description=...)`, available fields in the docstring.

### CRUD Actions

```
get_<resource>(id)        # Read one
list_<resource>(...)      # Read many
add_<resource>(...)       # Create
remove_<resource>(id)     # Delete
<action>_<resource>(id)   # State change (pause, resume)
```

### External Search

When querying APIs you don't control: `search_<service>(query: str, ...)`

## Response Design

### Envelope

```python
class ResourceList(BaseModel):
    items: list[Resource]
    total: int       # Total after filtering
    offset: int      # Current position
    has_more: bool   # More pages available
    hint: str | None # "Folders found. Increase depth to see files."
```

### ID Patterns

- Multi-source → prefix indicates origin: `gh_`, `jira_`
- Single source → native IDs are fine (UUIDs, integers, whatever)

## Query Engine

JMESPath with custom `search()` function for case-insensitive text search.

Pipeline: **Filter → Sort → Paginate → Project**

```python
filtered = apply_query(items, filter_expr, sort_by)      # list[T] - models preserved
paginated, total, has_more = paginate(filtered, limit, offset)
result = project(paginated, fields)                       # list[T] | list[dict]
```

### Type Safety Pattern

Keep Pydantic models throughout the pipeline, convert to dicts only at the end:

```python
def apply_query[T: BaseModel](items: list[T], ...) -> list[T]:
    """Filter/sort/limit. Returns original models for type safety."""
    data = [item.model_dump() for item in items]
    key_to_item = {getattr(item, key_field): item for item in items}
    # ... JMESPath operations on data ...
    return [key_to_item[d[key_field]] for d in data]

def project[T: BaseModel](items: list[T], fields: list[str] | None) -> list[T] | list[dict]:
    """Project fields. Returns models if no fields specified."""
    if not fields:
        return items  # No conversion
    return [item.model_dump(include=set(fields) | {key_field}) for item in items]
```

Benefits:
- Type checking works throughout pipeline
- `isinstance()` checks work (vs dict key checks)
- IDE autocompletion on intermediate results

## Hierarchical Data

Use `depth` parameter for folder aggregation:

```python
@mcp.tool
async def list_files(repo_id: str, depth: int = 1) -> FileList:
    """List files with folder aggregation.

    depth=1: Top-level only → [FolderEntry("src", file_count=42)]
    depth=2: One level deeper → [FolderEntry("src/components"), ...]
    depth=None: Flat list of all files
    """
```

## Error Design

Include recovery hints:

```python
# Bad
raise ValueError("Invalid ID")

# Good
raise ValueError(f"Invalid ID format: {id}. Expected gh_xxxxxxxx from search results.")
```

## Anti-Patterns

- Wrapping every API endpoint → only high-impact tools
- Returning bulk data → use pagination, filtering
- Overlapping tools → consolidate `list` + `search` + `filter`
- Opaque errors → include recovery hints
- Early dict conversion → keep models until projection at the end

## References

- [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)
- [MCP Specification](https://modelcontextprotocol.io/specification/2025-11-25)
- [SEP-1576: Token Bloat in MCP](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1576)
- [NLT: Natural Language Tools (ArXiv 2510.14453)](https://arxiv.org/abs/2510.14453)
- [Less is More (ArXiv 2411.15399)](https://arxiv.org/abs/2411.15399)
