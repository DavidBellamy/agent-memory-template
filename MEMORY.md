# Memory Index

## References
- [Example project](reference_example_project.md) -- Acme Dashboard: tech stack, repos, team, conventions
- [Example server](reference_example_server.md) -- Staging/production server access and deployment

## How to Use This File

Add one line per memory file. Keep entries under 150 characters. Claude reads this index at the start of every session to decide which memories are relevant.

### Adding a memory
1. Create a new file (e.g., `reference_my_cluster.md`) with frontmatter (see examples)
2. Add a line here pointing to it
3. Commit and push

### Memory types
- `reference_*.md` -- Pointers to external systems (servers, dashboards, docs)
- `user_*.md` -- Facts about you that help Claude tailor its behavior
- `feedback_*.md` -- Corrections and confirmations that guide Claude's approach
- `project_*.md` -- Active project context (goals, deadlines, decisions)
