## Obsidian MCP Context Loading
Use the Obsidian MCP server as the default source for saved context in the Obsidian vault at:
`/mnt/c/Users/pydi-pc/Desktop/plans`
When the task involves resuming prior work, planning, architecture, roadmap decisions, or references to previously
saved context, load context from the vault through the MCP server before making suggestions.

### Context loading order
If available, read context in this order:
1. `global/context.md`
2. the most recent file in `global/sessions/`
3. `<project>/context.md`
4. the most recent file in `<project>/sessions/`

### Project detection
Determine `<project>` from `pwd` using these mappings:
- `/home/pydi-ubuntu/chatSystem` → `chatSystem`
- `/home/pydi-ubuntu/garagenew` → `garagenew`
- `/home/pydi-ubuntu/nexus` → `nexus`
- otherwise use `global`

### How to interpret loaded context
- Treat `global/context.md` as shared background context across projects.
- Treat `global/sessions/` as recent cross-project history.
- Treat `<project>/context.md` as the active working state for the current project.
- Treat `<project>/sessions/` as recent project history and decisions.

### Loading rules
Only load Obsidian context when it is relevant, such as:
- `/resume`
- planning or architectural requests
- when the user refers to previous sessions, saved notes, roadmap, or earlier decisions
Do not load vault context for small isolated code edits unless the user explicitly asks.

### MCP failure behavior
If the Obsidian MCP server is unavailable or times out:
- do not fail the task
- continue without vault context
- mention briefly that saved Obsidian context could not be loaded

### Editing rules
Do not modify notes in the vault unless the user explicitly asks.
Prefer editing existing markdown files over creating new ones.
Do not auto-read `ideas/` unless the task is explicitly about brainstorming or idea review.