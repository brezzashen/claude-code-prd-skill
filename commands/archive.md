# PRD Archive (testing → completed)

Archive a feature from `docs/testing/` to `docs/completed/`, optionally writing an entry to a project feature index.

## Model Recommendation

Sonnet (requires domain judgment, accuracy-first)

## Parameters

`$ARGUMENTS` — Feature name or folder name (e.g., `McpService Architecture Optimization` or `06_mcp_service_optimization`). When no argument is provided, list all items pending archival for selection.

## Execution Steps

### Step 1: Locate Source Folder

- Search `docs/testing/` for a folder matching the argument
- Multiple matches → list candidates for the user to choose
- No match → prompt the user to confirm the name
- No argument → list all folders in `docs/testing/` for selection

### Step 2: User Confirmation for Acceptance

The `testing` → `completed` transition is a sealing operation; user confirmation is required:

```
Ready to archive "{feature_name}" (testing → completed).
Task completion status: {done}/{total} items checked.
Confirm acceptance passed? (y/n)
```

Proceed only after user confirms.

### Step 3: Determine Category Directory (OPTIONAL — project-specific)

> **Customize**: if your project organizes completed features by category (e.g., infrastructure / auth / UI / etc.), define your category map below and route every archive into the appropriate subdirectory. If you don't categorize, just put everything directly under `docs/completed/` and skip this step.

If categorization is in use:

1. Read the folder name + `proposal.md` (first 20 lines) to determine the category, using your project's category keyword table
2. Map the category name to a directory slug (e.g., `01_infrastructure`, `02_auth`, etc.)
3. If the target category directory does not exist, `mkdir -p docs/completed/{category_dir}`

Skip ahead to Step 4 if the destination is just `docs/completed/` directly.

### Step 4: Calculate Archive Number

If using categorized subdirectories, scan across **every** `docs/completed/<cat>/` subdirectory for the highest 3-digit numeric prefix — numbers are globally unique across categories:

```bash
ls docs/completed/*/ 2>/dev/null | grep -oE '^[0-9]{3,}_' | sort -n | tail -1
```

If using a flat `docs/completed/` (no subdirs), scan the top-level directly:

```bash
ls docs/completed/ | grep -oE '^[0-9]{3,}_' | sort -n | tail -1
```

`new_number = max + 1` (3+ digits, no zero-padding). If exceeding 999 → 4 digits.

### Step 5: Move and Rename

```bash
# Categorized
mv "docs/testing/{source_folder}" "docs/completed/{category_dir}/{new_number}_{feature_name}"

# Flat
mv "docs/testing/{source_folder}" "docs/completed/{new_number}_{feature_name}"
```

Keep the original feature name (strip the sequence number prefix).

### Step 6: Renumber testing Sequence

Renumber remaining folders in `docs/testing/` sequentially starting from 01, maintaining current sort order:

```
Before removal: 01_FeatureA  02_FeatureB  03_FeatureC
Remove 02_FeatureB →
After removal:  01_FeatureA  02_FeatureC
```

Execute silently without outputting renumbering details.

### Step 7: Update Document Header

Update the following in `docs/completed/{path}/{new_number}_{feature_name}/proposal.md`:
- `Status`: update to `Completed`
- `Date`: update to today's date (YYYY-MM-DD)

### Step 8: Feature Reflection (OPTIONAL self-evaluation)

> **Customize**: this step persists a structured self-evaluation of how the feature went. Useful for retrospectives and harness-quality tracking. Skip the step entirely if you don't want eval data, or wire `eval_data` into your own evaluation pipeline.

Before sealing, perform a structured self-evaluation. You ARE the model that built or reviewed this feature — evaluate it honestly with full context.

**8a. Reflect on the feature**

Consider:
- How well was this feature executed overall?
- Were there architecture pivots? What caused them?
- What was the hardest part? What went smoothly?
- Would you build it differently if starting over?

**8b. Output the evaluation inline**

```
## Feature Reflection: {feature_name}

| Dimension | Score | Assessment |
|-----------|-------|------------|
| Completion | {0-10}/10 | {how complete and polished is the final result} |
| Engagement | {0-10}/10 | {depth of investment across the feature lifecycle} |
| Confidence | {0-10}/10 | {how confident you are in the implementation quality} |
| Deliberation | {0-10}/10 | {were key design decisions thoroughly considered} |
| Frustration | {0-10}/10 | {how much friction was encountered} |
| Approach Satisfaction | {0-10}/10 | {was the chosen architecture the right call} |

**Key lesson**: {one generalizable takeaway from this feature}
```

Append this block to the archived `proposal.md` (under a `## Reflection` heading), or persist to your own JSONL/log file if you have one.

### Step 9: Update Feature Index (OPTIONAL — project-specific)

> **Customize**: if your project maintains a single index file listing all completed features (e.g., `docs/features.md` or `CHANGELOG.md`), append a new line to it. Otherwise, skip this step and rely on directory listing.

**9a. Generate Index Entry**

Extract a concise description from the archived `proposal.md` (core behavior + key tech/files, 30-120 characters).

Suggested entry format:

```
- **{new_number}** `{relative_path_from_completed}` — {concise description}
```

**9b. Append to Index**

If your index is split into category sections, locate the target section and insert there. If it's a flat list, append at the bottom.

**9c. Update File Header (if your index has a version header)**

Bump the patch version, update the date, and refresh the total feature count.

### Step 10: Output Report

```
**Expected Effect:** Archive and seal "{feature_name}", update completed index

**Transitioned File:** `docs/testing/{old_number}_{feature_name}` → `docs/completed/{path}/{new_number}_{feature_name}` (Status: Testing → Completed)

**Changes Made:**
- Folder moved to `{path}/{new_number}_{feature_name}`
- proposal.md status updated to "Completed", date updated to {today's date}
- {If 8: Feature reflection appended}
- {If 9: Feature index entry appended; index version bumped}
- testing/ remaining sequence numbers renumbered (executed silently)
```

## Rules

- All output in English
- `testing` → `completed` requires user confirmation that acceptance testing has passed before execution
- Archive numbers are not zero-padded (390 stays as 390; if exceeding 999 then four digits)
- If `proposal.md` does not exist, find any `.md` file in the folder to update the status
- If the folder contains only a single file (not the 3-file structure), archival is still supported
- Steps marked OPTIONAL can be skipped or deeply customized — they exist because real teams typically benefit from at least one of (categorization, reflection, index) but the right combination depends on the project
