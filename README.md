# Research Agents for Claude Code

## Architecture

```
research-agents/
├── README.md                  ← You are here
├── agents/
│   ├── summarizer-agent.md    ← AGENT: orchestrates paper ingestion (use with `claude -p`)
│   └── citation-agent.md     ← AGENT: orchestrates citation checking (use with `claude -p`)
├── skills/
│   ├── paper-summary/
│   │   └── SKILL.md           ← SKILL: single-document summarisation template
│   └── citation-scan/
│       └── SKILL.md           ← SKILL: single-passage similarity scan + scoring
```

### Agents vs Skills

| | Agent | Skill |
|---|---|---|
| **What** | An orchestrator prompt you run with `claude -p` | A reusable instruction set an agent calls for subtasks |
| **How to run** | `claude -p "$(cat agents/summarizer-agent.md)" --allowedTools ...` | Referenced by agents internally, or installed as a `.skill` |
| **Spawns subagents?** | Yes — one per document/passage | No — does one unit of work |
| **State** | Manages the full `research-kb/` directory | Reads/writes a single `.md` file or analysis |

### Workflow

```
┌─────────────────────────────────────────────────────┐
│  1. INGEST                                          │
│                                                     │
│  You: "Summarise these 5 papers"                    │
│  ↓                                                  │
│  summarizer-agent.md  (orchestrator)                │
│    ├── subagent 1 → skills/paper-summary/SKILL.md   │
│    ├── subagent 2 → skills/paper-summary/SKILL.md   │
│    ├── subagent 3 → skills/paper-summary/SKILL.md   │
│    ├── subagent 4 → skills/paper-summary/SKILL.md   │
│    └── subagent 5 → skills/paper-summary/SKILL.md   │
│  ↓                                                  │
│  research-kb/_index.md + research-kb/sources/*.md   │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│  2. CHECK CITATIONS                                 │
│                                                     │
│  You: "Check citations in my intro.tex"             │
│  ↓                                                  │
│  citation-agent.md  (orchestrator)                  │
│    ├── subagent A → skills/citation-scan/SKILL.md   │
│    ├── subagent B → skills/citation-scan/SKILL.md   │
│    └── subagent C → (re-reads PDF if not in KB)     │
│  ↓                                                  │
│  Citation report + corrected LaTeX + .bib entries   │
└─────────────────────────────────────────────────────┘
```

## Usage in Claude Code

### Option A: Run agents directly

```bash
# Summarise papers
claude -p "$(cat agents/summarizer-agent.md)

Process these papers into research-kb/:
1. /path/to/paper1.pdf
2. https://arxiv.org/abs/2401.12345
3. https://medium.com/@author/some-post"

# Check citations
claude -p "$(cat agents/citation-agent.md)

Check this LaTeX text against research-kb/:

\`\`\`latex
Transformer models rely on self-attention mechanisms that compute
weighted representations of input sequences \cite{vaswani2017}.
\`\`\`"
```

### Option B: Install skills for persistent access

Copy the `skills/` subdirectories into your Claude Code skills path:
```bash
cp -r skills/paper-summary ~/.claude/skills/
cp -r skills/citation-scan ~/.claude/skills/
```

Then the agents will auto-discover them when they spawn subagents.

### Option C: Use in CLAUDE.md project instructions

Add to your project's `CLAUDE.md`:
```markdown
## Research agents
- When I ask to summarise papers, follow: /path/to/agents/summarizer-agent.md
- When I ask to check citations, follow: /path/to/agents/citation-agent.md
- Subagent skills are in: /path/to/skills/
```
