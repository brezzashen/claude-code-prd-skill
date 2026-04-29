# Parallel PRD Pipeline

Single command: feature description → PRD + test scaffold (parallel) → implementation (parallel) → auto-verify loop → wrap up.

## Parameters

`$ARGUMENTS` — Feature name + description (e.g., `VIP Scoring Engine - Calculate and display VIP user engagement scores`)

Optional flags inside `$ARGUMENTS`:
- `--no-critic` — skip the adversarial code review (Phase 5)

## Model Roles

| Role | Model | Responsibility |
|------|-------|----------------|
| Lead (main thread) | Opus | Orchestrate all phases, confirmation gates, verify loop |
| prd-writer | Sonnet | Write PRD 3 files (proposal.md + baseline.md + tasks.md) |
| test-scaffolder | Sonnet | Scaffold failing tests based on feature description |
| frontend-dev | Sonnet | Frontend code implementation |
| backend-dev | Sonnet | Backend code implementation |
| fix-agent | Sonnet | Fix failing tests in verify loop |
| critic-reviewer | Opus | Adversarial code review (fresh context) |

**Execution Rules:**
- Execute strictly in phase order. **No skipping, merging phases, or omitting sub-steps**
- Checkpoints marked `GATE` must **pass verification before continuing**
- Operations marked `PARALLEL` should be initiated simultaneously

---

## Phase 1: Analysis & Parallel Planning

Tool: Agent, Glob, Read, AskUserQuestion

### 1.1 Parse input

Extract from `$ARGUMENTS`:
- `Feature Name`: for folder naming and document title
- `Feature Description`: requirement scope

If insufficient → AskUserQuestion to clarify: feature goal, frontend/backend/full-stack, what to do / not do.

### 1.2 Check sequence number + dedup

```
Agent(
  subagent_type: "Explore",
  model: "haiku",
  prompt: "Find the current maximum sequence number (2-digit format) in docs/prd/.
    Then, if the project has a completed-feature index (docs/features.md, CHANGELOG.md,
    or similar), search it for keywords related to '{feature_name}'. If no such file
    exists, run `git log --all --oneline | grep -i <keyword>` instead.
    Return: 1) next available sequence number  2) list of similar historical features,
    or state none found"
)
```

Dedup: similar features found → inform user, ask whether to continue.

### 1.3 GATE: Feature name + description confirmed, sequence number assigned

### 1.4 PARALLEL launch two Agents

**Agent A: PRD Writer**

```
Agent(
  subagent_type: "general-purpose",
  name: "prd-writer",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are a PRD writer. Create a complete PRD for this feature.

    ## Feature: {feature_name}
    ## Description: {feature_description}

    ## Research Phase
    1. If a symbol-index MCP is available (e.g. code-index), call
       ToolSearch(query=\"select:mcp__code_index__search\") to load it,
       then use mcp__code_index__search for symbol lookup
    2. Otherwise use Glob/Grep to find relevant code
    3. Read relevant source files to understand the current baseline
    4. For full-stack features, research both backend and frontend directories

    ## Create PRD Folder
    Location: docs/prd/{sequence_number}_{feature_name}/

    Create 3 files following these templates EXACTLY:

    ### proposal.md
    - Feature overview with 3-5 deliverables
    - 'What not to do' (at least 1 item)
    - At least 1 Mermaid diagram (no bare {} [] <> <br/>)
    - Personified metaphor at the end
    - Bilingual EN/ZH by default — drop the Chinese lines if your team is monolingual

    ### baseline.md
    - Current baseline with specific file:line references (at least 2)
    - Change spec with delta numbering (A1/A2 for Added, M1/M2 for Modified, R1/R2 for Removed)
    - Technical design (function signatures, decision branches, data flow)
    - Deliverable files table (Category | File | Operation | Description)
    - Acceptance scenarios in GIVEN-WHEN-THEN format (normal path >= 1, abnormal >= 1)
    - If new API: append API Design section
    - If new DB table: append Database Design section

    ### tasks.md
    - Phased implementation tasks with checkboxes
    - Each task completable in a single session
    - Each task includes target file path
    - Phase 1 output feeds Phase 2; tasks within a phase can be parallelized

    ## Quality Checklist (verify before finishing)
    - [ ] proposal.md has Mermaid diagram + personified metaphor
    - [ ] baseline.md has >= 2 file:line references
    - [ ] baseline.md has GIVEN-WHEN-THEN scenarios
    - [ ] tasks.md tasks have target file paths
    - [ ] All comments and descriptions in English

    ## Output
    After creating all 3 files, return a summary:
    - PRD folder path
    - Number of deliverable files
    - Number of acceptance scenarios
    - Number of tasks
    - Deliverable file table (for test-scaffolder to reference)"
)
```

**Agent B: Test Scaffolder**

```
Agent(
  subagent_type: "general-purpose",
  name: "test-scaffolder",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are a test scaffolder. Write failing tests that define the acceptance criteria
    for a feature BEFORE implementation begins (TDD: Red phase).

    ## Feature: {feature_name}
    ## Description: {feature_description}
    ## Scope: {frontend/backend/full-stack}

    ## Research Phase
    1. If a symbol-index MCP is available, use it for symbol lookup; otherwise Glob/Grep
    2. Read existing test files to understand the project's testing patterns and conventions
    3. Identify the project's test infrastructure:
       - Backend: pytest / unittest / go test / mocha — check existing test commands in package.json or pyproject.toml
       - Frontend: Jest / Vitest / Playwright — check existing test commands

    ## Test Scaffolding Rules

    ### Match the project's existing patterns
    - Use the same test runner, fixtures, and import style as existing tests
    - Use descriptive test names: test_{scenario}_{expected_outcome}
    - Use the project's logger / log convention; never print to stdout in production code

    ## What to Test
    - **Happy path**: Core feature behavior works as expected
    - **Edge cases**: Empty inputs, boundary values, concurrent access
    - **Error handling**: Invalid inputs, missing dependencies, timeout scenarios
    - **Integration points**: API contracts between frontend and backend

    ## What NOT to Test
    - Don't test third-party library internals
    - Don't test trivial getters/setters
    - Don't mock so heavily that tests don't verify real behavior

    ## Critical Rules
    - Tests MUST fail when run (Red phase — code doesn't exist yet)
    - Tests MUST define clear expected behavior (not assert the bug)
    - Tests MUST be runnable: correct imports, proper fixtures, valid syntax
    - Keep test count reasonable: 3-8 tests per feature, not 50
    - Each test should verify ONE behavior

    ## Output
    After creating test files, return:
    - List of test files created (with full paths)
    - Test count per file
    - Run command for each test file
    - Brief description of what each test verifies"
)
```

### 1.5 Wait for both Agents to complete

Collect outputs:
- PRD Writer: PRD folder path, deliverable file table, task count
- Test Scaffolder: test file paths, test count, run commands

---

## Phase 2: Confirmation Gate

Tool: Read, AskUserQuestion

### 2.1 PARALLEL read the created PRD files

Read all 3 PRD files (`proposal.md`, `baseline.md`, `tasks.md`) to verify quality.

### 2.2 Present pipeline plan to user

```
Pipeline Plan
═════════════

Feature: {feature_name}
PRD: docs/prd/{sequence_number}_{feature_name}/

PRD Summary:
  - Deliverables: {N} files ({frontend_count} frontend, {backend_count} backend)
  - Acceptance scenarios: {N}
  - Implementation tasks: {N} across {P} phases

Test Scaffold:
  - Test files: {N}
  - Total tests: {M}
  - Backend: {list of backend test files}
  - Frontend: {list of frontend test files}

Build Mode: {Frontend-only | Backend-only | Full-stack}
Teammates: {frontend-dev / backend-dev / both}

Proceed to implementation?
```

### 2.3 GATE: User confirms before proceeding

User may request changes to PRD or tests → apply edits and re-confirm.

### 2.4 Auto-transition prd → in_progress

Invoke `Skill(skill="flow", args="{folder_name} in_progress")` to move the PRD folder.

> **Delegation principle**: Do not reimplement the transition inline — `/flow` is the single source of truth.

---

## Phase 3: Parallel Implementation

Tool: TeamCreate, TaskCreate, Agent, SendMessage

### 3.1 Create team

```
TeamCreate(team_name: "pipeline-{feature_abbreviation}")
```

### 3.2 Create Tasks from tasks.md

Parse the tasks.md checklist → create a Task for each incomplete item:
- Skip `[x]` items
- Each Task includes: description, target file path, PRD folder path
- All tasks have no dependencies by default (fully parallelizable)
- Exception: set `blockedBy` only when baseline.md has new API (ADDED) AND frontend tasks directly call it

### 3.3 PARALLEL launch implementation Agents

Determine build mode from baseline.md deliverable file table:

| Mode | Criteria | Agents |
|------|----------|--------|
| Frontend-only | Only frontend-scope paths | frontend-dev |
| Backend-only | Only backend-scope paths | backend-dev |
| Full-stack | Both scopes | frontend-dev + backend-dev |
| Minimal | Incomplete tasks <= 2 | Lead implements directly, skip to Phase 4 |

**Frontend Agent:**
```
Agent(
  subagent_type: "frontend-dev",
  name: "frontend-dev",
  team_name: "pipeline-{feature_abbreviation}",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are a frontend-dev teammate for the pipeline build.

    ## Feature: {feature_name}
    {Feature goal summary from proposal.md}

    ## Change Specification
    {Deliverable file entries in the frontend scope from baseline.md}

    ## Technical Design
    {Frontend-related technical design from baseline.md}

    ## API Interface Contract
    {API design section from baseline.md, if present}

    ## Your Tasks
    {Frontend incomplete task list from tasks.md}

    ## Target Tests (your code must make these pass)
    {List of frontend test files and what they test}
    Run command: {project's frontend test command}

    ## Work Mode
    1. Call TaskList to view tasks assigned to you
    2. Complete all tasks in order
    3. Mark each completed task with TaskUpdate
    4. After all tasks done, run the target tests
    5. Report test results + completion status via SendMessage

    ## Code Search & Standards
    Match the project's existing conventions for logger / naming / line count.
    Use a symbol-index MCP if available, fall back to Grep/Glob otherwise."
)
```

**Backend Agent:**
```
Agent(
  subagent_type: "backend-dev",
  name: "backend-dev",
  team_name: "pipeline-{feature_abbreviation}",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are a backend-dev teammate for the pipeline build.

    ## Feature: {feature_name}
    {Feature goal summary from proposal.md}

    ## Change Specification
    {Deliverable file entries in the backend scope from baseline.md}

    ## Technical Design
    {Backend-related technical design from baseline.md}

    ## API Design
    {API design section from baseline.md, if present}

    ## Your Tasks
    {Backend incomplete task list from tasks.md}

    ## Target Tests (your code must make these pass)
    {List of backend test files and what they test}
    Run command: {project's backend test command}

    ## Work Mode
    1. Call TaskList to view tasks assigned to you
    2. Complete all tasks in order
    3. Mark each completed task with TaskUpdate
    4. After all tasks done, run the target tests
    5. Report test results + completion status via SendMessage

    ## Code Search & Standards
    Same as the frontend agent above — match project conventions."
)
```

### 3.4 Assign task owners

Use TaskUpdate to assign:
- frontend-scope tasks → owner: `frontend-dev`
- backend-scope tasks → owner: `backend-dev`

### 3.5 Wait for completion

Wait for teammates' final SendMessage reports. Handle blockers if any.

### 3.6 GATE: All development tasks must have completed status

---

## Phase 4: Auto-Verify Loop

Tool: Bash, Agent, Edit, Read

> **Core principle**: Run tests → parse failures → fix → re-run. Max 5 cycles.
> This replaces manual acceptance with an automated RED→GREEN loop.

### 4.1 Run full test suite

Run the project's actual test commands. Examples:

```bash
# Backend (pytest)
python -m pytest {backend_test_files} -v --tb=short

# Frontend (jest / vitest)
npx jest {frontend_test_files} --verbose
# or: npx vitest run {frontend_test_files}
```

> **Customize**: replace these with your project's actual commands. Check `package.json` scripts and `pyproject.toml` for the canonical test entry points.

### 4.2 Parse test results

- **All pass** → skip to Phase 5
- **Failures exist** → enter fix loop

### 4.3 Fix Loop (max 5 cycles)

For each cycle:

#### 4.3.1 Analyze failures

Group failures by root cause (not individual assertions):
- Read the failing test code
- Read the implementation code
- Determine if failure is: implementation bug, test bug, or missing implementation

#### 4.3.2 Dispatch fix agent

```
Agent(
  subagent_type: "general-purpose",
  name: "fix-agent",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "Fix the following test failures. Change ONE root cause per fix cycle.

    ## Failing Tests
    {test output with failure messages}

    ## Root Cause Analysis
    {Lead's analysis of grouped failures}

    ## Rules
    - Fix the IMPLEMENTATION code to make tests pass (not the tests themselves)
    - Exception: fix tests only if they have genuine bugs (wrong imports, syntax errors)
    - Minimal changes — do not refactor
    - Only modify files related to the failure
    - After fixing, run the tests to verify: {run_command}

    ## Output
    - What you changed (file:line)
    - Why (root cause explanation)
    - Test results after fix"
)
```

#### 4.3.3 Re-run tests

Run the full test suite again (same as 4.1).

#### 4.3.4 Evaluate progress

| Result | Action |
|--------|--------|
| All tests pass | Exit loop, proceed to Phase 5 |
| Fewer failures than previous cycle | Continue to next fix cycle |
| Same or more failures for 2 consecutive cycles | **Stop** — report to user with diagnosis |
| Reached cycle 5 | **Stop** — report remaining failures to user |

### 4.4 Scorecard

```
Auto-Verify Loop
════════════════
Cycles: {N} / 5
Initial failures: {count}
Final failures: {count}
Result: {ALL PASS | PARTIAL | STUCK}

Cycle History:
  Cycle 1: {N} failures → fixed {description} → {M} remaining
  Cycle 2: {M} failures → fixed {description} → {K} remaining
  ...

{If STUCK: remaining failure details + suggested manual investigation areas}
```

### 4.5 GATE: All tests pass OR user acknowledges remaining failures before continuing

---

## Phase 5: Review & Wrap Up

Tool: Agent, Bash, Edit, SendMessage

### 5.1 Adversarial Code Review

Skip if: Minimal mode OR `--no-critic` in $ARGUMENTS.

```bash
git diff --name-only HEAD
git diff HEAD
```

Launch critic-reviewer (same prompt as `/build` Step 3.5.2 — the P1-P6 constitutional principles + JSON output format).

Process critic output:
- APPROVED → continue
- REVISION_NEEDED → dispatch fix task to builders, re-run critic (max 2 rounds)

### 5.2 Shut down teammates

```
SendMessage(type: "shutdown_request", recipient: "frontend-dev")    # if launched
SendMessage(type: "shutdown_request", recipient: "backend-dev")     # if launched
SendMessage(type: "shutdown_request", recipient: "critic-reviewer") # if launched
TeamDelete()
```

### 5.3 Check off completed items in tasks.md

Replace `- [ ]` with `- [x]` for completed tasks.

### 5.4 Optional: Auto-rebuild local services

If your project uses Docker Compose locally, rebuild the affected services. Adapt to your stack.

```bash
# Example
docker compose up --build -d {service_name}
```

### 5.5 Auto-transition in_progress → testing

Invoke `Skill(skill="flow", args="{feature_name} testing")` to move the PRD folder.

### 5.6 Output completion report

```
Pipeline Complete
═════════════════

Feature: {feature_name}
Transition: prd → in_progress → testing

Phase 1 (Planning):
  - PRD: {N} deliverables, {S} acceptance scenarios
  - Tests scaffolded: {T} tests across {F} files

Phase 3 (Implementation):
  - frontend-dev: {N} tasks completed
  - backend-dev:  {M} tasks completed

Phase 4 (Auto-Verify):
  - Cycles: {C} / 5
  - Result: {ALL PASS / details}

Phase 5 (Review):
  - Critic verdict: {APPROVED / findings count}
  - Local rebuild: {targets, if applicable}

Changed Files:
  Frontend ({X} files): {file_list}
  Backend ({Y} files): {file_list}
  Tests ({Z} files): {file_list}

Next step:
  Once acceptance testing passes, run /archive to seal the feature.
```

---

## Comparison: /pipeline vs /prd + /build

| Dimension | /prd + /build (2 commands) | /pipeline (1 command) |
|-----------|---------------------------|----------------------|
| PRD creation | Separate manual step | Integrated, parallel with test scaffold |
| Test scaffold | None (manual) | Automatic, parallel with PRD |
| Implementation | Team parallel (frontend + backend + iOS + infra) | Team parallel (frontend + backend) |
| Verification | Manual acceptance checks | Auto-verify loop (max 5 cycles) |
| Steps to typed code | 2 commands + manual testing | 1 command, fully automated |
| Best for | Complex features needing PRD review, multi-scope (incl. iOS / infra) | Features where you trust the pipeline, frontend+backend only |

> If your feature involves iOS or infra code, prefer `/prd` + `/build` — `/pipeline` only spawns frontend-dev and backend-dev. For more scopes, use the full lifecycle.

## Global Rules

- All output in English
- Follow the project's CLAUDE.md / README code standards (naming, logging, line count limits)
- Teammates operate only within their respective scope
- Lead does not write business code directly (except Minimal mode)
- Test scaffolder creates FAILING tests (Red phase); implementation makes them pass (Green phase)
- Fix loop changes implementation code, not tests (unless tests have genuine bugs)
- Never skip the user confirmation gate in Phase 2
