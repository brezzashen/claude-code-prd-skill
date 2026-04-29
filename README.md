# /prd — A Claude Code slash command for writing PRDs

A single slash command that turns a one-line feature description into a fully-structured PRD folder with three files (`proposal.md` + `baseline.md` + `tasks.md`). Designed for [Claude Code](https://claude.com/claude-code), but the workflow applies to any agentic coding setup.

> **中文**：一个 Claude Code 斜杠命令，把 "用户记忆面板 - 长期记忆管理界面" 这样一句话的功能描述，变成 `docs/prd/03_user_memory_panel/` 目录下三份完整的 PRD 文档（提案 + 基线 + 任务）。

---

## Why three files?

A PRD that's one giant markdown gets read once and ignored. Splitting into three files matches three actual workflows:

| File | Audience | Read When |
|------|----------|-----------|
| `proposal.md` | Designer, PM, exec, future-you | Deciding whether to build |
| `baseline.md` | Reviewer, implementer | Reviewing the change spec, writing tests |
| `tasks.md` | Implementer (often a sub-agent) | Picking the next task to code |

The same separation also matches three model tiers — `proposal.md` benefits from the strongest model (creative framing + diagrams), `tasks.md` is mostly mechanical decomposition.

## What the command does

```
/prd User Memory Panel - Management interface for displaying user long-term memory
```

Walks 7 steps:

1. **Parse & confirm** — extract feature name + description; ask if ambiguous
2. **Sequence + dedup** — pick the next `NN_` number under `docs/prd/`, search the project's feature index for duplicates
3. **Architecture & history recon** — 3 parallel sub-agents map relevant modules, related historical features, and known pitfalls
4. **Baseline read** — sub-agents pull current behavior + line-numbered file references
5. **Write 3 files** — VERBATIM templates for `proposal.md` / `baseline.md` / `tasks.md`
6. **Self-check** — gate on Mermaid syntax, GWT coverage, file:line references, etc.
7. **Output report** — summary block with the metaphor

Heavy steps (2/3/4) are delegated to Haiku/Sonnet sub-agents to keep the main Opus context cheap.

## Output structure

```
docs/prd/
└── 03_user_memory_panel/
    ├── proposal.md      # Bilingual EN/ZH, mermaid diagrams, one-sentence metaphor
    ├── baseline.md      # Current state + ADDED/MODIFIED/REMOVED deltas + GWT acceptance
    └── tasks.md         # Phased checkboxes, each task = one session
```

### `proposal.md` highlights

- **Bilingual EN/ZH by default** — English-primary text + `> **中文**：` reading-aid blockquotes. Drop the Chinese if your team is monolingual; the structure still works.
- **Mermaid-only diagrams** — no ASCII art, with strict syntax rules (no bare `{}` / `[]` / `<>` / `<br/>`).
- **Personified metaphor** — every PRD ends with a one-sentence everyday-life metaphor + technical breakdown. Forces the writer to explain the feature in terms a non-engineer would understand.

### `baseline.md` highlights

- **Numbered deltas** — `A1/A2` Added, `M1/M2` Modified, `R1/R2` Removed. Easy to reference in PR descriptions and commit messages.
- **GWT acceptance scenarios** — Given/When/Then, with explicit normal-path + edge-case coverage requirement.
- **`file.py:45-80` references mandatory** — gates the writer on actually having read the code.

### `tasks.md` highlights

- **Single-session granularity** — each task is sized for one Claude Code session; no "implement the entire feature" mega-tasks.
- **Phased** — Phase N output is Phase N+1 input; tasks within a phase can run in parallel.

## Install

Drop the file into your project (or user-level) `.claude/commands/`:

```bash
# Project-level (committed with repo, shared with team)
mkdir -p .claude/commands
curl -o .claude/commands/prd.md \
  https://raw.githubusercontent.com/brezzashen/claude-code-prd-skill/main/commands/prd.md

# User-level (available across all your projects)
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/prd.md \
  https://raw.githubusercontent.com/brezzashen/claude-code-prd-skill/main/commands/prd.md
```

Then in Claude Code:

```
/prd <feature name> - <one-line description>
```

## Optional project conventions

The command works with zero setup, but it's noticeably better when your project has any of:

- **A completed-feature index** (`docs/features.md`, `CHANGELOG.md`, `docs/completed.md`) — Step 2 dedup + Step 3 history recon search this before falling back to `git log`.
- **An experience / lessons-learned library** (`docs/experience.md`, `.claude/rules/experience.md`) — Step 3 sub-agent C scans this for known pitfalls; if absent, sub-agent C is skipped.
- **A symbol-index MCP** (e.g. [`code-index`](https://github.com/) exposing `mcp__code_index__search` / `deps` / `module_info` / `architecture_overview`) — Steps 3–4 use it for cheap symbol lookup; falls back to `Glob` / `Grep` if not installed.

None of these are required. The command degrades gracefully.

## Customizing for your project

The skill is opinionated but easy to adjust. Common tweaks:

| Want to change | Where |
|----------------|-------|
| Output folder (default `docs/prd/`) | Step 5 folder path + Step 7 output report |
| Drop bilingual EN/ZH proposal | Section 5A "bilingual rules" — remove `> **中文**：` lines and `/ 中文标题` suffixes |
| Stricter / looser self-check gates | Step 6 table |
| Different model tiers | "Model Delegation Strategy" table at top |
| More/fewer recon sub-agents | Step 3 (sub-agents A/B/C) |

The command is a single markdown file — fork it, edit it, commit it.

## Why bilingual?

The default proposal template carries Chinese reading-aid blockquotes alongside English. This is intentional for teams (like mine) that:

- Write code, comments, commit messages, and PR descriptions in English
- Discuss design and review in Chinese in chat / meetings
- Want a single PRD doc both audiences can skim without translating

If that's not your team — drop the Chinese blocks. The structural value (problem → architecture → boundaries → metaphor) is language-agnostic.

## Origins

Extracted from the internal toolset of [Mars Agent](https://marsdata.ai), generalized for public use. Several conventions referenced in the original (Mars-specific feature index, experience library, code-index MCP) are now optional probes rather than hard dependencies.

## License

MIT — see [LICENSE](./LICENSE).

## Contributions

Issues + PRs welcome. Especially interested in:

- Translations of the proposal template to other language pairs (JP/EN, KR/EN, etc.)
- Per-language self-check rules (e.g., Mermaid linting variants)
- Examples folder showing real PRDs generated by the command
