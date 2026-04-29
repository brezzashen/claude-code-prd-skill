# PRD Creation

Based on a feature description, create a complete PRD folder under `docs/prd/` with three files: `proposal.md`, `baseline.md`, and `tasks.md`.

## Parameters

`$ARGUMENTS` — Feature name + brief description (e.g., `User Memory Panel - Management interface for displaying user long-term memory`).

## Model Delegation Strategy

When executed by Opus, delegate heavy work to cheaper sub-agents to save tokens:

| Step | Executor | Model | Reason |
|------|----------|-------|--------|
| 1. Parse & confirm | Main thread | Opus | Needs to understand user intent |
| 2. Check sequence number + dedup | Task sub-agent | Haiku | Pure directory scan + index lookup |
| 3. Architecture & history recon | Task sub-agents | Sonnet | Parallel index queries + git history, build full context |
| 4. Read current baseline | Task sub-agent | Sonnet | Code comprehension, doesn't need Opus-level reasoning |
| 5. Create 3 files | Main thread | Opus | Quality-critical, strongest creative capability |
| 6. Self-check | Main thread | Opus | Quality control |
| 7. Output report | Main thread | Opus | Final presentation |

When executed by a non-Opus model, skip delegation and execute all steps directly.

**Execution Rules:**
- Execute strictly in step order. **No skipping, merging steps, or omitting sub-steps**
- Template areas marked `VERBATIM` must have their **structure copied exactly**, only replacing `{placeholder}` content
- Checkpoints marked `GATE` must **pass verification before continuing to the next step**
- The `Tool` noted in each step is the recommended tool for that step; use it preferentially
- Operations marked `PARALLEL` should be initiated simultaneously; do not wait sequentially

---

## Optional Project Conventions

Some steps reference project-level files that are **optional** — if your repo doesn't have them, simply skip those probes:

- **Completed feature index** (e.g., `docs/features.md`, `CHANGELOG.md`, `docs/completed.md`): used in Step 2 dedup and Step 3 history recon. If absent, fall back to `git log --all --oneline | grep -i <keyword>`.
- **Experience / pitfalls library** (e.g., `docs/experience.md`, `docs/lessons-learned.md`, `.claude/rules/experience.md`): used in Step 3 sub-agent C. If absent, skip sub-agent C entirely.
- **Symbol-index MCP** (e.g., the `code-index` MCP exposing `mcp__code_index__search` / `deps` / `module_info` / `architecture_overview`): used in Steps 3–4 for cheap symbol lookup. If not installed, fall back to `Glob` / `Grep`.

The Steps below name these conventions explicitly; treat them as suggestions and adapt to your project's actual layout.

---

## Execution Flow

### Step 1: Parse & Confirm

Tool: None (pure text analysis)

1.1 Extract two fields from `$ARGUMENTS`:
  - `Feature Name`: used for folder naming and document title
  - `Feature Description`: used to understand requirement scope

1.2 Determine if parameters are sufficient:
  - Name + description are both clear → continue to Step 2
  - Missing description / ambiguous → use AskUserQuestion to confirm: feature goal, what to do / not do, involves frontend/backend/full-stack

GATE: Must have both `Feature Name` and `Feature Description` to continue

---

### Step 2: Check Sequence Number + Dedup

Tool: Task (subagent_type="Explore", model="haiku")

Delegate to a Haiku sub-agent to complete directory scanning and index lookup in one pass:

```
Task prompt template:
"Find the current maximum sequence number (2-digit format) in docs/prd/.
  Then, if the project has a completed-feature index (docs/features.md,
  CHANGELOG.md, or similar), search it for keywords related to '{feature_name}'.
  If no such file exists, run `git log --all --oneline | grep -i <keyword>` instead.
  Return: 1) next available sequence number  2) list of similar historical
  features (number + name), or state none found"
```

2.3 Dedup decision (main thread processes sub-agent results):
  - No similar features → continue to Step 3
  - Similar archived features found → inform user of historical implementation numbers and names, ask whether to continue

GATE: Sequence number confirmed + dedup passed (or user confirmed to continue) before proceeding

---

### Step 3: Architecture & History Reconnaissance

Tool: Agent (subagent_type="Explore", model="sonnet") — PARALLEL sub-agents

Before writing any PRD content, build a full picture of the feature area by querying the code index and version history. Launch up to 3 parallel sub-agents:

PARALLEL sub-agents:

```
Sub-agent A (architecture overview) prompt template:
"Build an architecture map for the feature area: {feature_description}

  Steps:
  1. If a symbol-index MCP is available (e.g. code-index), call
     mcp__code_index__architecture_overview() to get the full project layer
     structure. Otherwise, list top-level source directories with `ls` /
     `tree -L 2` and infer layers from naming conventions.
  2. Identify which modules/layers are relevant to this feature
  3. For each relevant module, call mcp__code_index__module_info(module_path='<module>')
     when available; otherwise read the module's README or top-level files.
     Capture:
     - Layer and responsibility
     - Public API surface
     - Cross-boundary dependencies
  4. Return: relevant modules list (with layer, responsibility, key public APIs),
     cross-module dependency map, architectural constraints that the PRD must respect"

Sub-agent B (feature & version history) prompt template:
"Research the history and evolution of features related to: {feature_description}

  Steps:
  1. If the project has a completed-feature index, read it and collect ALL
     entries whose keywords overlap with this feature. Otherwise, run
     `git log --all --oneline | grep -iE '<keyword1>|<keyword2>'` and read
     the matching commit messages.
  2. For each related historical feature, note: feature name, category, and
     what it accomplished
  3. Run: git log --oneline -30 --all -- '{relevant_paths}'
     to find recent commits touching the relevant code area
  4. Check docs/prd/ for any existing PRDs in the same feature area — read
     their proposal.md to understand prior design decisions
  5. Return: related completed features (name + category + what it did),
     recent commit summary (last 30 relevant commits),
     any prior PRD decisions that constrain this new feature"

Sub-agent C (experience & pitfalls) prompt template:
"Check for known pitfalls and lessons relevant to: {feature_description}

  Steps:
  1. If the project has an experience / lessons-learned library (e.g.
     docs/experience.md), match keywords from the feature description
     against its index, note any matching sections.
  2. If matches found, read the detailed content for those sections
  3. Scan the completed-feature index (or `git log`) for features that were
     later fixed or upgraded (indicates past pain points)
  4. Return: applicable experience entries (section + one-line conclusion),
     known pitfalls the PRD should address, past features that needed rework

  If the project has neither an experience library nor a meaningful change
  history, return 'no relevant pitfalls found' and exit early."
```

For narrowly-scoped features (single module, no cross-layer concerns), sub-agent C may be skipped.

3.4 Synthesize reconnaissance (main thread aggregates all sub-agent results):

Produce a **Context Brief** (not written to file — used as working memory for Steps 4-5):
- **Architecture snapshot**: relevant modules, their layers, and cross-boundary deps
- **Historical context**: what has been built before, what was learned
- **Constraints & pitfalls**: experience entries, prior design decisions, known traps
- **Delta from history**: what is genuinely new vs. what extends/modifies existing work

GATE: Context Brief must contain at least: 1 architecture module identified + 1 historical feature or commit found. If the feature area is truly greenfield (no history), explicitly state so.

---

### Step 4: Read Current Baseline

Tool: Agent (subagent_type="Explore", model="sonnet")

Delegate to a Sonnet sub-agent for code research. Leverage the Context Brief from Step 3 to focus the search — sub-agents should target the modules and files already identified in the architecture snapshot rather than searching blindly.

When the feature involves both frontend and backend, launch two parallel sub-agents:

PARALLEL sub-agents:

```
Sub-agent A (backend research) prompt template:
"Research the backend current state for the following feature: {feature_description}

  [Context from Step 3 recon]:
  - Relevant modules: {modules_from_context_brief}
  - Related completed features: {historical_features}
  - Known pitfalls: {experience_entries}

  [Search Rules] If a symbol-index MCP is available, prioritize it for
  symbol lookup to minimize token usage. Extract key symbol names
  (function/class/module names) from the feature description, and call
  the index tools one by one for precise location:
    mcp__code_index__search(query='<symbol_name>')   — symbol search
    mcp__code_index__deps(symbol='<symbol_name>')    — call relationships
  Fall back to Glob/Grep when the index yields no results, or when the
  index MCP is not installed.

  Steps:
  1. Extract symbol names from the description, look each up to locate
     file paths and line numbers
  2. Read relevant backend source files based on results
  3. Return: key file paths (with line numbers, e.g. file.py:45-80),
     current behavior description (1~3 paragraphs), key interface signatures"

Sub-agent B (frontend research) prompt template:
"Research the frontend current state for the following feature: {feature_description}

  [Context from Step 3 recon]:
  - Relevant modules: {modules_from_context_brief}
  - Related completed features: {historical_features}
  - Known pitfalls: {experience_entries}

  [Search Rules] If a symbol-index MCP is available, prioritize it for
  symbol lookup. Extract key symbol names (component/hook/function names)
  from the feature description, and call the index tools one by one:
    mcp__code_index__search(query='<symbol_name>')   — symbol search
    mcp__code_index__deps(symbol='<symbol_name>')    — call relationships
  Fall back to Glob/Grep when the index yields no results, or when the
  index MCP is not installed.

  Steps:
  1. Extract symbol names from the description, look each up to locate
     file paths and line numbers
  2. Read relevant frontend source files based on results
  3. Return: key file paths (with line numbers),
     current behavior description, key data structures"
```

For pure backend/frontend features, launch only one sub-agent.

4.3 Organize baseline information (main thread aggregates sub-agent results):
  - Key file paths (with line numbers: `file.py:45-80`)
  - Current behavior description (1~3 paragraphs)
  - Key data structures or interface signatures

GATE: Must obtain at least 2 related source file paths + be able to write specific file paths before continuing

---

### Step 5: Create Folder and 3 Files

Tool: Write (create 3 files)

Folder path: `docs/prd/{sequence_number}_{feature_name}/`

Create 3 files in the following order, each strictly following its corresponding VERBATIM template:

---

#### 5A. proposal.md (Overview File — Bilingual EN/ZH)

VERBATIM template:

```markdown
# {Feature Name} / {中文功能名}

> Version: v1.0 | Date: {YYYY-MM-DD} | Status: PRD

## Proposal / 提案

{English description of the problem and goal}

> **中文**：{Natural Chinese translation — reading aid, not word-for-word}

**What to do / 要做的事：**
- **{Item}** ({中文名}) — {English description}
- ...

**What not to do / 不做的事：**
- {English scope exclusion} ({中文简述})
- ...

## Architecture Overview / 架构概览
> All Mermaid diagrams are centralized in this file

{At least 1 Mermaid diagram — add inline Chinese annotations in node labels where helpful, e.g. "Decision Matrix 决策矩阵"}

{Optional: summary table with bilingual columns for quick overview}

---

> **Understand this in one sentence / 一句话理解：** {A metaphor using an everyday life scenario}
>
> **中文**：{Chinese version of the metaphor}
>
> **Technical breakdown / 技术拆解：** {Connect key technical concepts using the metaphor, keeping technical terms but making them intuitive through analogy}
>
> **中文**：{Chinese version of the technical breakdown}
```

proposal.md bilingual rules:
- **proposal.md is the ONLY bilingual file** — baseline.md and tasks.md remain English-only
- The bilingual format is opinionated: it works well for teams that mix English-primary code with Chinese-primary discussion. If your team is monolingual, drop the `> **中文**：` lines and the `/ 中文标题` suffixes — the rest of the structure still applies.
- Section headers: `## English Title / 中文标题` (inline, not blockquote)
- Key paragraphs: English first, then `> **中文**：` blockquote with natural Chinese translation
- Bullet items: bold English term + parenthesized Chinese `({中文})` + English description
- Tables: add Chinese annotations in cells where helpful (e.g., `Pipeline 管道模式`)
- Mermaid nodes: add inline Chinese where it aids comprehension (e.g., `"Decision Matrix 决策矩阵"`)
- Metaphor section: provide both English and Chinese versions
- Chinese serves as **reading aid**, not replacement — English remains the primary text
- Use natural Chinese prose, not word-for-word translation

proposal.md general rules:
- If "What to do" exceeds 5 items → suggest user split into multiple PRDs
- "What not to do" must have at least 1 item to define clear boundaries
- Mermaid: do not use bare `{}` `[]` `<>` `<br/>`; use natural language descriptions
- Mermaid `style` must specify both `fill` and `color`
- Personified metaphor: everyday scenario as the skeleton, technical terms as the flesh; do not remove technical vocabulary

---

#### 5B. baseline.md (Review File)

VERBATIM template:

```markdown
# {Feature Name} — Baseline

## Current Baseline
> Describe the system's current behavior after reading relevant module code

{1~3 paragraphs, must include specific file paths such as `src/services/auth.ts:45-80`}

## Change Specification

### ADDED
{Each item numbered A1/A2/A3..., describing entirely new behavior not present in the system}

### MODIFIED
{Each item numbered M1/M2/M3..., must indicate "Before → After"}

### REMOVED
{Each item numbered R1/R2/R3..., with deletion reason. Omit this section if nothing is removed}

## Technical Design
> Core flow + decision conditions + data flow (architecture diagrams go in proposal.md; this section is text-only)

{Include: key function signatures, decision condition branches, data flow description}

## Deliverable Files

| Category | File | Operation | Description |
|----------|------|-----------|-------------|
| {Frontend/Backend/Config} | {file_path} | {Create/Modify/Delete} | {One-line description} |

## Acceptance Scenarios

### Scenario: {Verb+Noun, describing the behavior being verified}
- GIVEN {what state the system is in}
- WHEN {what action the user or system takes}
- THEN {what is expected to happen}
- AND {additional assertion, optional}
```

baseline.md rules:
- If unable to write specific file paths in the current baseline → understanding is insufficient, go back to Step 3 to read more code
- Delta numbering: A1/A2 (Added), M1/M2 (Modified), R1/R2 (Removed), for easy reference later
- Brand new feature → only ADDED; refactoring/optimization → mainly MODIFIED; architecture upgrade → all three
- Deliverable file operation types must correspond to the deltas
- GWT coverage requirement: normal path >= 1 scenario + abnormal/edge >= 1 scenario
- Permission/isolation-related features must cover unauthorized access scenarios
- When involving new database tables, append a "Database Design" section (DDL + indexes + field descriptions)
- When involving new APIs, append an "API Design" section (path + method + request/response body)

---

#### 5C. tasks.md (Execution File)

VERBATIM template:

```markdown
# {Feature Name} — Tasks

## Implementation Tasks

### Phase 1: {Name}
- [ ] 1.1 {Specific task, completable in a single session}
- [ ] 1.2 {Specific task}

### Phase 2: {Name}
- [ ] 2.1 {Specific task}
- [ ] 2.2 {Specific task}
```

tasks.md rules:
- Granularity: each task should be completable within a single session
- Phased: Phase 1 output is Phase 2 input; tasks within a phase can be parallelized
- Task descriptions must include target file paths (corresponding to deliverable files)
- Large features should append "Milestones" and "Risks & Mitigations" sections

GATE: All 3 files must be fully created before continuing

---

### Step 6: Self-Check

Before outputting the report, verify each item:

| Check Item | Pass Condition |
|------------|----------------|
| Context Brief was produced | Architecture snapshot + historical context present |
| proposal.md has Mermaid diagram | At least 1 |
| proposal.md is bilingual (if bilingual mode used) | Title, Proposal, What to do/not do, metaphor all have EN + ZH |
| proposal.md has personified metaphor | "Understand in one sentence" + "Technical breakdown" with both EN + ZH versions |
| baseline.md has specific file paths | At least 2 `file:line` references |
| baseline.md deltas have numbering | A1/M1/R1 format |
| baseline.md GWT scenarios | Normal >= 1 + Abnormal >= 1 |
| tasks.md task granularity | Each item completable in a single session |
| Mermaid syntax | No bare `{}` `[]` `<>` `<br/>` |

If any check fails → fix before continuing

---

### Step 7: Output Report

VERBATIM output format:

```
PRD Created

Location: docs/prd/{sequence_number}_{feature_name}/
Files:
  - proposal.md (Proposal + {N} architecture diagrams + personified metaphor)
  - baseline.md (Baseline + {A}A/{M}M/{R}R changes + {S} acceptance scenarios)
  - tasks.md ({P} phases / {T} tasks)

---

> **Understand this in one sentence:** {repeat metaphor}
>
> **Technical breakdown:** {repeat technical breakdown}
```

## Global Rules

- All output in English (proposal.md may include Chinese reading aids per the bilingual rules)
- Date format: YYYY-MM-DD, use today's date
- File encoding: UTF-8
