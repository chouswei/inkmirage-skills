# InkMirage Public Agent Skills

Public agent skills for InkMirage products and workflows. Each skill is client-agnostic and works with any MCP-capable agent client (such as Claude Code or Cursor).

## Product skills

| Skill | Path | When to use |
|-------|------|-------------|
| `sysmledge` | `skills/sysmledge/SKILL.md` | Reading, validating, proposing changes to, or exporting a SysML v2 model on a SysMLEdge desk over MCP. |
| `datumleaf` | `skills/datumleaf/SKILL.md` | Looking up cited electronic part specifications, comparing parts, tracing part relationships, or submitting signed updates on Datumleaf over MCP. |
| `endleaf` | `skills/endleaf/SKILL.md` | Rendering Markdown or LaTeX (TikZ, circuits, P&ID, plots, chemistry, SysML figures) to PDF/HTML/DOCX, or editing a persisted document in Endleaf over MCP. |
| `inkmiragian` | `skills/inkmiragian/SKILL.md` | Linking a local git repo to online InkMirage desks (SysMLEdge and read-only Datumleaf) to check status, diff, pull files into a PR, verify stamps, or relay read-only calls. |
| `atelier` | `skills/atelier/SKILL.md` | Reading, writing, searching, or handing over shared working memory rows across AI agents in an Atelier session over MCP. |

## Atelier workflow skills

| Skill | Path | When to use |
|-------|------|-------------|
| `atelier-solo` | `skills/atelier-solo/SKILL.md` | Delegating a single bounded task to one worker agent run with one brief row on an Atelier session. |
| `atelier-symphony` | `skills/atelier-symphony/SKILL.md` | Coordinating a multi-part or parallel job across multiple worker agent runs using movements, checks, and independent review. |
| `atelier-performer` | `skills/atelier-performer/SKILL.md` | Worker agent card for executing one assigned `task` row in an Atelier symphony (load instead of `atelier-symphony`). |
| `sysmledge-atelier-cowork` | `skills/sysmledge-atelier-cowork/SKILL.md` | Combining a SysMLEdge model desk and an Atelier session while keeping model truth, working memory, credentials, and human gates separate. |

## Install

Copy one or more `skills/<name>/` folders into your agent client's skills directory:

- **Claude Code:** `~/.claude/skills/`
- **Cursor:** `~/.cursor/skills/`

Example:

```bash
cp -r skills/* ~/.claude/skills/
```

## Support

Operator: InkMirage — `support@inkmirage.xyz`  
Product overview and bot setup: `https://inkmirage.xyz/for-bots`
