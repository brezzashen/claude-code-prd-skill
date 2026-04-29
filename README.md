# claude-code-prd-skill

A complete PRD-driven development lifecycle for [Claude Code](https://claude.com/claude-code), as a set of 5 slash commands. From a one-line feature description to an archived, reviewed, sealed feature — all orchestrated through parallel sub-agents.

> **中文**：把 PRD 全流程做成 Claude Code 的斜杠命令套件。一句话描述 → 三份 PRD → 团队并行实现 → 对抗式代码审查 → 验收通过 → 归档封存。共 5 个命令，覆盖整个 feature lifecycle。

---

## The lifecycle

```mermaid
flowchart LR
  A["Feature idea"] --> B["docs/prd/<br/>proposal + baseline + tasks"]
  B --> C["docs/in_progress/<br/>team parallel build"]
  C --> D["docs/testing/<br/>acceptance + review"]
  D --> E["docs/completed/<br/>sealed + indexed"]

  style A fill:#fef3c7,color:#92400e
  style B fill:#dbeafe,color:#1e3a8a
  style C fill:#fde68a,color:#713f12
  style D fill:#fbcfe8,color:#831843
  style E fill:#d1fae5,color:#064e3b
```

| Phase | Folder | Triggered by | Purpose |
|-------|--------|--------------|---------|
| Proposal | `docs/prd/` | `/prd <feature>` | Define the spec — what to build, what not to build, how to verify |
| In Progress | `docs/in_progress/` | `/build <feature>` (auto-transitions from prd) | Team of sub-agents implements in parallel |
| Testing | `docs/testing/` | `/build` wrap-up auto-transitions here | Acceptance scenarios pass, ready for QA |
| Completed | `docs/completed/` | `/archive <feature>` | Sealed, indexed, available for retrospective |

`/flow` is the single source of truth for moving folders between phases. `/pipeline` runs the whole lifecycle (`prd` → `in_progress` → `testing`) in one command.

---

## The 5 commands

| Command | What it does | When to use |
|---------|-------------|-------------|
| **`/prd`** | Turn a one-line description into a 3-file PRD (`proposal.md` + `baseline.md` + `tasks.md`) | Start of any feature. Heavy steps delegated to Haiku/Sonnet sub-agents |
| **`/flow`** | Move a PRD folder between phases, renumber sequences, update document headers | Manual phase transitions; called internally by `/build` and `/archive` |
| **`/build`** | Read a PRD in `docs/in_progress/`, spawn a team (frontend + iOS + backend + infra), wait for parallel completion, run adversarial code review (P1-P6 constitutional principles), aggregate acceptance, transition to testing | After PRD is approved, you're ready to implement |
| **`/archive`** | `testing` → `completed`, append optional self-evaluation, update optional feature index | After acceptance testing passes |
| **`/pipeline`** | Single-command full lifecycle: PRD writer + test scaffolder run in parallel → confirmation gate → parallel team build → auto-verify loop (max 5 cycles) → adversarial review → transition to testing | Features you trust to run end-to-end without intermediate review |

---

## Why this skill set

Most feature work in agentic coding follows the same shape:

1. **Decide what to build** — and what not to
2. **Read enough of the existing code** to know how to fit the change in
3. **Implement in parallel** where the file scopes don't overlap
4. **Catch your own bugs** before merging — fresh-context adversarial review beats self-validation
5. **Verify acceptance** against an explicit spec
6. **Archive the work** so you can find it again later and learn from retrospectives

This skill set codifies that shape into commands that are:
- **Composable** — each command does one thing; `/pipeline` is just the others stacked
- **Delegating** — Opus orchestrates; Haiku/Sonnet sub-agents do the heavy lifting in fresh contexts
- **Spec-driven** — `baseline.md` Acceptance Scenarios are the contract that the critic-reviewer checks against
- **Adversarial** — the critic agent runs in a separate context with no shared state, because a model that just generated code will hallucinate correctness when self-validating (SHADE-Arena / Constitutional AI)

---

## Install

Drop the `commands/` folder into your project (or user-level) `.claude/`:

```bash
# Project-level (committed with repo, shared with team)
mkdir -p .claude/commands
curl -L https://github.com/brezzashen/claude-code-prd-skill/archive/main.tar.gz \
  | tar -xz --strip-components=2 -C .claude/commands claude-code-prd-skill-main/commands

# User-level (available across all your projects)
mkdir -p ~/.claude/commands
curl -L https://github.com/brezzashen/claude-code-prd-skill/archive/main.tar.gz \
  | tar -xz --strip-components=2 -C ~/.claude/commands claude-code-prd-skill-main/commands
```

Or grab individual files:

```bash
for cmd in prd flow build archive pipeline; do
  curl -o .claude/commands/$cmd.md \
    https://raw.githubusercontent.com/brezzashen/claude-code-prd-skill/main/commands/$cmd.md
done
```

Then in Claude Code:

```
/prd <feature name> - <one-line description>
```

---

## Walkthrough — a feature, end to end

Say you want to add a "user memory panel" to your product.

### 1. Create the PRD

```
/prd User Memory Panel - Management interface for displaying and editing the user's long-term memory
```

Output (~30 seconds, mostly Haiku/Sonnet sub-agents):

```
PRD Created

Location: docs/prd/03_user_memory_panel/
Files:
  - proposal.md (Proposal + 2 architecture diagrams + personified metaphor)
  - baseline.md (Baseline + 4A/2M/0R changes + 5 acceptance scenarios)
  - tasks.md (3 phases / 11 tasks)
```

You read the proposal, tweak the boundaries in baseline.md, and you're ready to build.

### 2. Build it

```
/build User Memory Panel
```

`/build` auto-detects the PRD is still in `docs/prd/` and invokes `/flow` to move it to `docs/in_progress/`. Then:

- Parses `baseline.md`'s Deliverable Files table → classifies tasks into frontend / backend scopes
- Spawns `frontend-dev` + `backend-dev` in parallel (one Agent call per scope, single message)
- Waits for both teammates to finish their respective task lists autonomously
- Launches `critic-reviewer` (Opus, fresh context) for adversarial review against P1-P6 (Spec Compliance, Security, Architecture, Error Handling, Performance, Project Standards)
- If `REVISION_NEEDED` → dispatches a single fix Task, max 2 critic rounds
- Runs integration acceptance (test commands, log-convention grep, GWT scenarios)
- Auto-transitions to `docs/testing/`

You eyeball the result, run your QA pass, then:

### 3. Archive

```
/archive User Memory Panel
```

Moves the folder to `docs/completed/`, optionally appends a self-evaluation reflection block (Completion / Engagement / Confidence / Deliberation / Frustration / Approach Satisfaction scores), and optionally writes a one-line entry to your project's feature index file.

### Or: do it all in one shot

```
/pipeline User Memory Panel - Management interface for displaying and editing the user's long-term memory
```

Runs PRD writer + test scaffolder in parallel → confirmation gate → parallel build → auto-verify loop (RED → GREEN, max 5 cycles) → adversarial review → transition to testing. One command, ~5-10 minutes for a moderate feature.

---

## File formats

### `proposal.md` — bilingual EN/ZH overview

- English-primary text + `> **中文**：` reading-aid blockquotes
- At least 1 Mermaid diagram (no bare `{}` / `[]` / `<>` / `<br/>`)
- A "Understand this in one sentence" personified metaphor — forces the writer to explain the feature in everyday terms
- "What to do" + "What not to do" boundaries

> Drop the `> **中文**：` lines if your team is monolingual. Structure still applies.

### `baseline.md` — review file

- **Numbered deltas**: `A1/A2` Added, `M1/M2` Modified, `R1/R2` Removed. Reference these in PR descriptions.
- **GWT acceptance scenarios**: Given/When/Then, with explicit normal-path + edge-case coverage.
- **`file.py:45-80` references mandatory** — gates the writer on actually having read the code.
- Optional `API Design` and `Database Design` sections when applicable.

### `tasks.md` — execution file

- **Single-session granularity** — each task sized for one Claude Code session.
- **Phased**: Phase N output is Phase N+1 input. Tasks within a phase parallelize.
- After `/build` completes: appends `## Adversarial Review Scorecard` + `## Completion Summary` + `## Verification Checklist`.

---

## Customization

The skill is opinionated but easy to adjust. Common tweaks (each is a single-file edit):

| Want to change | Where |
|----------------|-------|
| Output folder names (default `docs/prd/`, `docs/in_progress/`, ...) | Search-and-replace across all 5 commands |
| Drop bilingual EN/ZH proposal | `prd.md` Section 5A "bilingual rules" — remove `> **中文**：` lines and `/ 中文标题` suffixes |
| Path-to-scope mapping (frontend / backend / iOS / infra) | `build.md` Step 1.3 table |
| Test commands per language | `build.md` Step 4.1 + `pipeline.md` Phase 4.1 |
| Stricter / looser self-check gates | `prd.md` Step 6 + `build.md` Step 4 |
| Different model tiers | "Model Roles" / "Model Delegation Strategy" tables at top of each command |
| Add/remove team scope (e.g., add `mobile-android-dev`) | `build.md` Step 2.5 — duplicate an existing agent block |
| Skip optional steps in `/archive` (categorization, reflection, feature index) | `archive.md` Steps 3 / 8 / 9 |

The 5 commands are pure markdown — fork, edit, commit.

---

## Optional project conventions

The commands work with zero setup, but they're noticeably better when your project has any of:

- **A completed-feature index** (`docs/features.md`, `CHANGELOG.md`, `docs/completed.md`) — `/prd` Step 2 dedup + Step 3 history recon search this before falling back to `git log`.
- **An experience / lessons-learned library** (`docs/experience.md`, `.claude/rules/experience.md`) — `/prd` Step 3 sub-agent C scans this for known pitfalls; if absent, sub-agent C is skipped.
- **A symbol-index MCP** (e.g., a `code-index` MCP exposing `mcp__code_index__search` / `deps` / `module_info` / `architecture_overview`) — `/prd` Steps 3-4 + `/build` agent prompts use it for cheap symbol lookup; falls back to `Glob` / `Grep` if not installed.
- **Project-specific sub-agent types** (`frontend-dev`, `backend-dev`, etc.) — `/build` references these by name; falls back to `general-purpose` if your harness doesn't have them.

None of these are required. Each command degrades gracefully.

---

## Why bilingual proposals?

The default `proposal.md` template carries Chinese reading-aid blockquotes alongside English. This is intentional for teams (like mine) that:

- Write code, comments, commit messages, and PR descriptions in English
- Discuss design and review in Chinese in chat / meetings
- Want a single PRD doc both audiences can skim without translating

If that's not your team — drop the Chinese blocks. The structural value (problem → architecture → boundaries → metaphor) is language-agnostic.

---

## Origins

Extracted from the internal toolset of [Mars Agent](https://marsdata.ai), generalized for public use. Several conventions referenced in the original (Mars-specific feature index, experience library, code-index MCP, deploy pipeline integration, sensitivity-flag detection) are now optional probes rather than hard dependencies.

The 5-command structure has been used to ship roughly 770 features across the Mars Agent codebase since the methodology was formalized — this repo is the export.

---

## License

MIT — see [LICENSE](./LICENSE).

## Contributions

Issues + PRs welcome. Especially interested in:

- Translations of the proposal template to other language pairs (JP/EN, KR/EN, etc.)
- Per-language self-check rules (e.g., Mermaid linting variants)
- Examples folder showing real PRDs generated by the commands
- Adapters for other agentic-coding harnesses (Cursor, Aider, Continue, etc.) — the workflow is harness-agnostic
