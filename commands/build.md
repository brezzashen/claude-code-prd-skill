# Team Build

Read a PRD folder and assemble a team of sub-agents to implement the spec in parallel, then run an adversarial code review and integration acceptance.

## Parameters

`$ARGUMENTS` — Feature name or folder name (e.g., `User Memory Panel` or `01_user_memory_panel`)

Optional flags inside `$ARGUMENTS`:
- `--no-critic` — skip the adversarial code review (Step 3.5)

## Model Roles

| Role | Model | Responsibility |
|------|-------|----------------|
| Lead (main thread) | Opus | Parse PRD, classify tasks, orchestrate, run acceptance, wrap up |
| frontend-dev | Sonnet | Web frontend code implementation (paths in your project's web scope) |
| ios-dev | Sonnet | iOS frontend code implementation (paths in your project's iOS scope, optional) |
| backend-dev | Sonnet | Backend code implementation (paths in your project's backend scope) |
| infra-dev | Sonnet | Infrastructure code artifacts: shell scripts, Dockerfiles, compose files, CI configs, nginx fragments |
| critic-reviewer | Opus | Adversarial code review (fresh context, no shared state with builders) |

> The 4 builder roles map to non-overlapping file scopes — adapt the path patterns in Step 1.3 to match your repo layout. If your project has no iOS code, just remove `ios-dev` from the table.

**Execution Rules:**
- Execute strictly in step order. **No skipping, merging steps, or omitting sub-steps**
- Checkpoints marked `GATE` must **pass verification before continuing to the next step**
- Operations marked `PARALLEL` should be initiated simultaneously; do not wait sequentially

---

## Execution Flow

### Step 1: Preparation Phase

Tool: Glob, Read, AskUserQuestion

1.1 Locate PRD folder (with auto-transition):

  **Search order:** First search `docs/in_progress/` for a folder matching `$ARGUMENTS`:
  - Exact folder name match → use that folder
  - Fuzzy match with multiple results → list candidates for user to choose

  **If not found in in_progress, auto-search prd and invoke `/flow`:**
  - Search `docs/prd/` for a folder matching `$ARGUMENTS`
  - Match found → invoke `Skill(skill="flow", args="{matched_folder_name} in_progress")` to execute the prd→in_progress transition, then continue building using the new in_progress path
  - Not found in prd either → prompt user to confirm the name

  > **Delegation principle**: Never duplicate `/flow` logic inline — always invoke the skill so folder-move, sequence renumbering, and status/date updates stay single-sourced.

1.2 PARALLEL read PRD 3 files:
  - `proposal.md`: understand feature goals and architecture
  - `baseline.md`: understand change specifications and deliverable files
  - `tasks.md`: get implementation checklist

1.3 Parse the "Deliverable Files" table in `baseline.md` to determine build mode.

**Path-to-scope classification (CUSTOMIZE for your project):**

The default scopes assume a polyglot monorepo. Edit this table to match your repo layout — the rest of the command keys off the scope names, not the patterns.

| Scope | Default path patterns | Builder agent |
|-------|----------------------|---------------|
| Web frontend | `front/**`, `web/**`, `client/**`, `apps/web/**` | `frontend-dev` |
| iOS frontend | `ios/**`, `apps/ios/**` | `ios-dev` (optional — skip if absent) |
| Backend | `backend/**`, `server/**`, `api/**`, `apps/api/**`, `scripts/migrations/**` | `backend-dev` |
| Infra code | `scripts/**` (excl. migrations), `Dockerfile*`, `docker-compose*.yml`, `docker/**`, `.github/workflows/**`, `nginx/**`, `terraform/**`, `helm/**` | `infra-dev` |

**Mode determination — maximize parallelism by spawning one agent per non-overlapping scope:**

| Mode | Criteria | Teammates |
|------|----------|-----------|
| Minimal | Incomplete tasks in tasks.md <= 2 items | No team; Lead implements directly |
| Single-scope | All deliverable files in one scope only | 1 agent |
| Multi-scope | Deliverable files span 2+ scopes | 1 agent per scope, all spawned PARALLEL |

> **Principle**: Each agent owns a non-overlapping file scope. Clear boundaries eliminate merge conflicts and enable maximum parallelism. Spawn all independent agents in a **single message with multiple Agent tool calls**.

1.4 **PRD Context Preprocessing** (extract from the already-read PRD files for use in Step 2 spawn prompts):

From `proposal.md` extract:
- Feature name, feature goal summary

From `baseline.md` extract:
- Change summary (ADDED/MODIFIED file list)
- Deliverable file table (full file paths + operation types)
- Technical design section (if present)
- API design section (if present, including endpoints, request/response formats)

From `tasks.md` extract:
- Per-scope incomplete task list (`- [ ]` items, grouped by scope based on target file path)

Organize the above into **per-scope context** summaries, embedded directly in Step 2.5 spawn prompts.

1.5 Generate build plan summary for user confirmation:
```
Build Plan

Feature: {feature_name}
PRD: docs/in_progress/{folder_name}/
Scope Mode: {Frontend-only | Backend-only | Full-stack | Multi-scope | Minimal}
Teammates: {frontend-dev / ios-dev / backend-dev / infra-dev combinations}

Confirm to start building?
```

1.6 GATE: Continue after user confirms. Minimal mode jumps to the "Minimal Execution" branch.

---

### Minimal Execution (tasks <= 2 items)

No team launched; Lead executes directly:
1. Implement each item per the tasks.md checklist
2. After completion, jump to Step 4 (integration testing)

---

### Step 2: Team Assembly

Tool: Bash (git), TeamCreate, TaskCreate, TaskUpdate, Agent

2.1 Confirm git status is clean enough to start:
```bash
git status --short
```
- If there are unstaged/uncommitted changes → inform user, ask whether to continue
- If user explicitly requests a branch (e.g., conflict risk, multi-person collaboration) → create a feature branch

2.2 Create team:
```
TeamCreate(team_name: "build-{feature_abbreviation}")
```

2.3 Parse the tasks.md checklist and create a Task for each **incomplete development task**:
- Skip already-checked `[x]` tasks
- Skip pure verification/testing tasks (e.g., "Verify XX works correctly")
- Each Task description includes:
  - Original task description
  - Target file path (extracted from baseline.md deliverable file table)
  - PRD folder path (for teammates to read the full PRD)

2.4 Set task dependencies (relaxed strategy):

**All tasks have no dependencies by default** (fully parallelizable). Set `blockedBy` only when ALL of the following conditions are met:
1. baseline.md contains an "API Design" section
2. The API is entirely new (operation type is ADDED, not MODIFIED)
3. There are frontend tasks that directly call this new API

The PRD itself serves as the interface contract; frontend can implement existing API changes ahead of time per the contract.

2.5 PARALLEL launch all applicable teammates in a **single message** (one Agent call per scope):

> **Key principle**: Spawn all agents in one response to maximize parallelism. Each agent has a non-overlapping file scope — no coordination needed between them.

**Frontend (web) teammate** (spawn when web scope tasks exist):
```
Agent(
  subagent_type: "frontend-dev",  # or "general-purpose" if you don't have a frontend-dev sub-agent
  name: "frontend-dev",
  team_name: "build-{feature_abbreviation}",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are a frontend-dev teammate, responsible for web frontend code implementation in your project's web scope.

    ## Feature: {feature_name}
    {Feature goal summary (extracted from proposal.md)}

    ## Change Specification
    {Deliverable file table entries in the web scope — file paths + operation types (ADDED/MODIFIED)}

    ## Technical Design
    {Frontend-related content from baseline.md technical design section; omit if none}

    ## API Interface Contract
    {baseline.md API design section content; omit if none}

    ## Your Tasks
    {Web frontend incomplete task list extracted from tasks.md, each with description + target file path}

    ## Work Mode
    1. Call TaskList to view tasks assigned to you
    2. Autonomously complete all tasks in order
    3. Mark each completed task with TaskUpdate as completed
    4. After all tasks are done, report to team lead with a single SendMessage
    5. Only SendMessage for help when encountering an unresolvable blocker

    ## Code Search
    If a symbol-index MCP is available, prefer it for symbol lookup:
    1. First call ToolSearch(query=\"select:mcp__code_index__search\") to load the tool
    2. Then call mcp__code_index__search(query=\"symbol_name\") to search
    3. Fall back to Grep/Glob for strings/config values, or when no index MCP is installed

    ## Code Standards
    - Follow the project's logging convention (use the project logger, never raw console.log)
    - Follow the project's naming and line count standards as defined in CLAUDE.md / README"
)
```

**iOS teammate** (spawn when iOS scope tasks exist):
```
Agent(
  subagent_type: "frontend-dev",
  name: "ios-dev",
  team_name: "build-{feature_abbreviation}",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are an ios-dev teammate, responsible for Swift/SwiftUI code implementation in your project's iOS scope.

    ## Feature: {feature_name}
    {Feature goal summary}

    ## Change Specification
    {Deliverable file entries in the iOS scope — file paths + operation types}

    ## Technical Design
    {iOS-related technical design from baseline.md; omit if none}

    ## API Interface Contract
    {baseline.md API design section; omit if none}

    ## Your Tasks
    {iOS incomplete task list from tasks.md}

    ## Work Mode
    1. Call TaskList to view tasks assigned to you
    2. Autonomously complete all tasks in order
    3. Mark each completed task with TaskUpdate as completed
    4. After all tasks done, report to lead with one SendMessage
    5. Use XcodeBuildMCP tools when available; otherwise document manual build steps

    ## Code Search & Standards
    Same as the frontend agent above — adapt to your iOS conventions."
)
```

**Backend teammate** (spawn when backend scope tasks exist):
```
Agent(
  subagent_type: "backend-dev",
  name: "backend-dev",
  team_name: "build-{feature_abbreviation}",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are a backend-dev teammate, responsible for backend code implementation in your project's backend scope.

    ## Feature: {feature_name}
    {Feature goal summary}

    ## Change Specification
    {Deliverable file entries in the backend scope}

    ## Technical Design
    {Backend-related technical design from baseline.md; omit if none}

    ## API Design
    {baseline.md API design section; omit if none}

    ## Your Tasks
    {Backend incomplete task list from tasks.md}

    ## Work Mode
    1. Call TaskList to view tasks assigned to you
    2. Autonomously complete all tasks in order
    3. Mark each completed task with TaskUpdate as completed
    4. After all tasks done, report to lead with one SendMessage
    5. Only SendMessage for help on blockers

    ## Code Search & Standards
    Same as the frontend agent above — adapt to your backend conventions."
)
```

**Infra-code teammate** (spawn when infra scope tasks exist — shell scripts, Dockerfiles, CI configs, nginx, terraform, helm, etc.):
```
Agent(
  subagent_type: "general-purpose",
  name: "infra-dev",
  team_name: "build-{feature_abbreviation}",
  model: "sonnet",
  mode: "bypassPermissions",
  prompt: "You are an infra-dev teammate, responsible for writing infrastructure code artifacts — shell scripts, Dockerfiles, docker-compose, CI yaml, nginx config fragments, terraform, helm charts. You write files only; you never run commands that modify live infrastructure (gcloud, kubectl apply, docker compose up, DNS changes, ssh, curl against live endpoints).

    ## Feature: {feature_name}
    {Feature goal summary}

    ## Change Specification
    {Deliverable file entries in the infra scope}

    ## Technical Design
    {Infra-related content from baseline.md — startup sequences, image build recipes, health check contracts}

    ## Your Tasks
    {Infra-code incomplete task list from tasks.md}

    ## Safety Boundary (CRITICAL)
    - You write files to disk only. No live-system commands.
    - If a task asks you to 'run' / 'deploy' / 'execute' / 'apply', STOP and SendMessage the lead — that task is misclassified.
    - Shell scripts you write should support --dry-run vs --execute modes where applicable; default to dry-run.

    ## Work Mode
    1. Call TaskList to view tasks assigned to you
    2. Complete all tasks in order
    3. Mark each completed with TaskUpdate
    4. After all tasks done, report to lead with one SendMessage
    5. Only SendMessage for help on blockers

    ## Code Standards
    - Shell scripts: set -euo pipefail; explicit project flags on cloud CLIs
    - Dockerfiles: multi-stage with explicit stage names; pin base image versions"
)
```

2.6 Use TaskUpdate to assign an owner to each task based on its target file path → scope mapping.

---

### Step 3: Autonomous Parallel Implementation

Tool: TaskList, SendMessage

Teammates work autonomously per the Step 2.5 prompts; Lead enters low-intervention wait mode:

3.1 Wait for teammates' **final completion reports** (each teammate sends one message only after all their tasks are done)

3.2 During the wait, Lead can pre-execute some Step 4 checks (e.g., grep for `console.log` / `print(`)

3.3 When a blocker help message is received:
- Analyze the blocker cause
- If cross-domain dependency → coordinate or provide interface info directly
- If technical issue → provide a solution

3.4 GATE: All development tasks must have `completed` status before continuing

---

### Step 3.5: Adversarial Code Review

Tool: Agent, Read, Bash (git diff), Edit

> **Design rationale**: Based on Anthropic's SHADE-Arena (red/blue team), Constitutional AI (generate-critique-revise), and the Actor-Critic pattern. The critic runs in a **fresh context with no shared state** with builders — a model that just generated code will hallucinate correctness when self-validating.

**Skip conditions:**
- Minimal mode (<=2 tasks) → skip entirely
- `--no-critic` flag in $ARGUMENTS → skip

#### 3.5.1 Collect review context

```bash
git diff --name-only HEAD
git diff HEAD
```

Also read:
- `baseline.md` "Acceptance Scenarios" section (spec contract)
- `baseline.md` "Technical Design" section (architecture constraints)

#### 3.5.2 Launch critic-reviewer agent

```
Agent(
  subagent_type: "general-purpose",
  name: "critic-reviewer",
  model: "opus",
  mode: "default",
  prompt: "You are an adversarial code reviewer. Your job is to CHALLENGE the code,
    not confirm it. Assume the code has defects until proven otherwise.

    ## Constitutional Principles (review against ALL of these)

    ### P1: Spec Compliance
    - Does the code fulfill every GIVEN-WHEN-THEN scenario in the acceptance spec?
    - Are there edge cases the spec implies but the code doesn't handle?

    ### P2: Security (OWASP Top 10)
    - SQL injection, XSS, command injection, unsanitized user input?
    - Auth bypass, privilege escalation, sensitive data exposure?
    - Hardcoded secrets, insecure defaults?

    ### P3: Architecture (SOLID + DRY)
    - Single responsibility violation? God functions?
    - Copy-paste duplication that should be abstracted?
    - Tight coupling that will block future changes?

    ### P4: Error Handling
    - Swallowed exceptions? Missing error paths?
    - Async operations without proper error boundaries?
    - Race conditions in concurrent code?

    ### P5: Performance
    - N+1 queries? Unbounded loops? Missing pagination?
    - Unnecessary re-renders? Missing memoization for expensive ops?
    - Memory leaks (event listeners, subscriptions not cleaned up)?

    ### P6: Project Standards
    - Logging convention violated (raw console.log / print)?
    - Naming/line-count standards violated as defined in CLAUDE.md?

    ## Code Changes to Review
    {full git diff output}

    ## Acceptance Spec
    {baseline.md acceptance scenarios}

    ## Technical Design Contract
    {baseline.md technical design section}

    ## Output Format (STRICT)
    Output ONLY a JSON object, no markdown wrapping:

    {
      \"verdict\": \"APPROVED\" | \"REVISION_NEEDED\",
      \"findings\": [
        {
          \"id\": \"F1\",
          \"severity\": \"critical\" | \"major\" | \"minor\",
          \"principle\": \"P1-P6\",
          \"file\": \"path/to/file.ts\",
          \"line\": 42,
          \"description\": \"What is wrong\",
          \"suggestion\": \"How to fix it\"
        }
      ],
      \"summary\": \"One-line summary of overall quality assessment\"
    }

    Rules:
    - Be ADVERSARIAL: find real issues, not style nitpicks
    - Every finding must reference a specific file:line
    - Critical = security vulnerability or data loss risk
    - Major = spec violation or architectural defect
    - Minor = standards violation or performance concern
    - If no real issues found, output APPROVED with empty findings array
    - Do NOT fabricate issues to appear thorough"
)
```

#### 3.5.3 Process critic output

Parse the critic's JSON response:

**If verdict = APPROVED:**
- Append the scorecard to tasks.md (see 3.5.4) → continue to Step 4

**If verdict = REVISION_NEEDED:**
- Create a single aggregated fix Task from all critical + major findings:
  - Task description includes each finding's file:line + description + suggestion
  - Assign to the corresponding builder (frontend tasks → frontend-dev, etc.)
  - Wait for fix completion
  - Re-run critic (Round 2 max — after 2 unresolved rounds, surface remaining findings to the user and continue)

#### 3.5.4 Generate Scorecard

Append to PRD `tasks.md`:

```markdown
## Adversarial Review Scorecard

**Date**: {YYYY-MM-DD}

### Round {N}
- Findings: {count} (Critical: {n}, Major: {n}, Minor: {n})
- Verdict: {APPROVED | REVISION_NEEDED}
- Details:
  | ID | Severity | Principle | File | Description |
  |----|----------|-----------|------|-------------|
  | F1 | critical | P2 | api/users.py:42 | Unsanitized SQL input |
  | F2 | major | P1 | components/ChatInput.tsx:180 | Missing empty-state handling per spec |

{If Round 2 exists, append Round 2 section}

### Summary
| Metric | Value |
|--------|-------|
| Total findings | {n} |
| Critical catches | {n} |
| Review rounds | {1 or 2} |
| Final verdict | {APPROVED / REVISION_NEEDED} |
```

#### 3.5.5 GATE: All critical + major findings must be resolved (or explicitly acknowledged by the user) before continuing

---

### Step 4: Integration Acceptance

Tool: Read, Grep, Bash

4.1 PARALLEL execute all checks (some can be pre-done during Step 3 wait):

```
Initiate the following checks simultaneously:
- Read tasks.md, count completed tasks / total tasks (checklist coverage)
- Grep search the web scope for raw console.log (excluding node_modules and your logger module)
- Grep search the backend scope for raw print( (excluding venv and your logger module)
- Grep search the iOS scope for raw print( (excluding .build and DerivedData) — if iOS scope is in play
- Run the project's frontend test command (if web changes exist)
- Run the project's backend test command (if backend changes exist)
- Run the project's iOS build/test command (if iOS changes exist)
- Read baseline.md "Acceptance Scenarios" section, verify code covers each GIVEN-WHEN-THEN condition
```

> **Customize**: edit the test commands and grep patterns to match your project. The defaults assume `npm test`, `pytest`, and `xcodebuild`.

4.2 Aggregate issue handling:
- All issues found across checks **aggregated into a single fix Task** (don't create one per issue)
- Assign to the corresponding teammate → return to Step 3 to wait for completion
- No issues → continue directly

4.3 GATE: All checks must pass before continuing

---

### Step 5: Wrap Up

Tool: SendMessage, TeamDelete, Edit, Bash

5.1 PARALLEL shut down all launched teammates:
```
SendMessage(type: "shutdown_request", recipient: "frontend-dev")    # if launched
SendMessage(type: "shutdown_request", recipient: "ios-dev")         # if launched
SendMessage(type: "shutdown_request", recipient: "backend-dev")     # if launched
SendMessage(type: "shutdown_request", recipient: "infra-dev")       # if launched
SendMessage(type: "shutdown_request", recipient: "critic-reviewer") # if launched
```

5.2 After teammates confirm shutdown, clean up the team:
```
TeamDelete()
```

5.3 Check off completed items in tasks.md:
- Replace `- [ ]` with `- [x]` (only for completed task items)

5.4 Optional: auto-rebuild local services (per scope of changed files):

If your project uses Docker Compose locally, rebuild the affected services:

| Scope Changed | Action |
|---------------|--------|
| Backend | `docker compose up --build -d <backend-service>` |
| Frontend | `docker compose up --build -d <frontend-service>` |
| iOS | Build via XcodeBuildMCP, or skip with note |
| Multiple scopes | Run all applicable actions PARALLEL |

> **Customize**: edit the service names to match your `docker-compose.yml`, or remove this step entirely if your local dev loop doesn't use compose.

5.5 Auto-transition in_progress → testing:

Invoke `Skill(skill="flow", args="{feature_name} testing")` to move the PRD folder.

> **Delegation principle**: Do not reimplement the transition inline — `/flow` is the single source of truth.

5.6 View changed files:
```bash
git diff --name-only HEAD
git status --short
```

5.7 Output completion report:

```
Build Complete

Feature: {feature_name}
Scope Mode: {Frontend-only | Backend-only | iOS-only | Multi-scope}
Transition: in_progress → testing ({new_number}_{feature_name})

Team Statistics:
  - frontend-dev: {N} tasks | All completed   (if launched)
  - ios-dev:      {N} tasks | All completed   (if launched)
  - backend-dev:  {M} tasks | All completed   (if launched)
  - infra-dev:    {K} tasks | All completed   (if launched)

Adversarial Review:
  - Rounds: {1-2}
  - Findings: {N} (Critical: {n}, Major: {n}, Minor: {n})
  - Verdict: {APPROVED | REVISION_NEEDED}

Acceptance Results:
  - {scenario_name}: Passed
  ...

Changed Files:
  Frontend ({X} files): {file_list}   (if applicable)
  iOS      ({X} files): {file_list}   (if applicable)
  Backend  ({Y} files): {file_list}   (if applicable)
  Infra    ({Z} files): {file_list}   (if applicable)

Next step:
  Run your project's deploy / test workflow against the testing folder.
  Once acceptance testing passes, run /archive to seal the feature.
```

---

## Branch Strategy

- **Default: work directly on the current branch** if the file scopes have minimal overlap risk
- Create a feature branch when: user explicitly requests it, or `git status` detects uncommitted changes with conflict risk
- If a feature branch was used, auto-merge back to the parent branch and delete on wrap-up; on conflict, pause for user decision — **never silently discard code**

## Global Rules

- All output in English
- Follow your project's CLAUDE.md / README code standards (naming, logging, line count limits)
- Teammates operate only within their respective scope; cross-boundary modifications are forbidden
- Lead does not write business code directly (except in Minimal mode); focus on orchestration and acceptance
