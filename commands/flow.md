# PRD Phase Transition

Transition a PRD folder from its current phase to the next phase: `prd` → `in_progress` → `testing` → `completed`.

## Model Recommendation

This command primarily moves and renames files. Choose a model based on the scenario:

| Transition Type | Recommended Model | Reason |
|-----------------|-------------------|--------|
| `prd` → `in_progress` / `testing` → `completed` (simple transition) | Haiku | Pure file operations, no creative work needed |
| `in_progress` → `testing` (requires writing completion summary) | Sonnet | Needs to understand development content and write a summary |

## Parameters

`$ARGUMENTS` — Feature name or folder name (e.g., `User Memory Panel` or `03_user_memory_panel`), optionally followed by a target phase (e.g., `User Memory Panel testing` to force transition to testing)

## Phase Directories

| Phase | Directory | Number Format |
|-------|-----------|---------------|
| Proposal | `docs/prd/` | 2-digit `01-99` |
| In Progress | `docs/in_progress/` | 2-digit `01-99` |
| Testing | `docs/testing/` | 2-digit `01-99` |
| Completed | `docs/completed/` | 3-digit `100-999` (globally unique) |

> **Customize**: if your project already uses different folder names (e.g., `proposals/`, `wip/`, `qa/`, `done/`), update the table above and the search/move logic below to match. The 4-phase model is the load-bearing idea — the directory names are not.

## Execution Flow

### Step 1: Locate Source Folder

- Search for a folder matching the argument across `docs/prd/`, `docs/in_progress/`, and `docs/testing/`
- Multiple matches → list candidates for the user to choose
- No match → prompt the user to confirm the name

### Step 2: Determine Target Phase

Normal transition order: `prd` → `in_progress` → `testing` → `completed`

- Default: transition to the next phase
- If a target phase is specified in the arguments, use the specified phase
- `testing` → `completed` requires user confirmation that acceptance testing has passed

### Step 3: Calculate Target Sequence Number

- Read the current maximum sequence number in the target directory
- New number = max + 1
- `prd` / `in_progress` / `testing` use 2-digit numbers (`01-99`)
- `completed` uses 3-digit numbers (`100-999`), globally unique across category subdirectories if you use them

### Step 4: Execute Move

- Move the entire folder to the target directory
- Rename to `{new_number}_{feature_name}`

### Step 5: Renumber Source Directory

Renumber remaining folders in the source directory sequentially starting from 01, maintaining current sort order:

```
Before removal: 01_FeatureA  02_FeatureB  03_FeatureC
Remove 02_FeatureB →
After removal:  01_FeatureA  02_FeatureC
```

Execute silently without outputting renumbering details.

### Step 6: Update Document Header

Update the following in `proposal.md` (or the main PRD document):
- `Status`: update to the target phase name (e.g. `In Progress`, `Testing`, `Completed`)
- `Date`: update to today's date

### Step 7: Phase-Specific Actions

#### in_progress → testing

Append the following to the end of `tasks.md`:

```markdown
## Completion Summary
> 3-5 sentences describing what was done, which modules were changed, and the core logic

## Verification Checklist

### Completeness
- [ ] All implementation tasks checked off
- [ ] All ADDED requirements have corresponding code
- [ ] All REMOVED code has been cleaned up

### Correctness
- [ ] All acceptance scenarios verified and passed
- [ ] Edge cases handled correctly

### Consistency
- [ ] Implementation matches the technical design (discrepancies must be noted with reasons)
- [ ] Naming conventions comply with project standards
```

Fill in the "Completion Summary" content based on actual development work.

#### testing → completed

Remind the user to run `/archive` afterward (or use `/archive` instead of this command directly), so that any project-level feature index gets updated.

### Step 8: Output Report

After the transition is complete, output the following in this format:

```
**Expected Effect:** {Purpose of this transition, e.g. entering development phase / entering testing phase / archiving}

**Transitioned File:** `{source_path}` → `{target_path}` (Status: {old_phase} → {new_phase})

**Changes Made:**
- Folder moved and renamed to `{new_number}_{feature_name}`
- proposal.md status updated to "{new_phase_name}", date updated to {today's date}
- {in_progress→testing: Completion summary and verification checklist appended to tasks.md}
- {testing→completed: Prompt to run /archive}
- Source directory remaining sequence numbers renumbered (executed silently)
```

## Rules

- All output in English
- If the folder contains only a single PRD file (not the 3-file structure), transition is still supported
- `testing` → `completed` requires user confirmation that acceptance testing has passed before execution
