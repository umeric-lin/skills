---
name: ado-story-points-by-epic
description: Use when the user gives one or more Azure DevOps project names plus a time reference (current iteration, previous iteration, a specific date, or an iteration/sprint name) and asks to total, roll up, or summarize User Story story points grouped by Epic — e.g. "统计 B2B Platform 和 MOD China 当前迭代按 Epic 汇总的 Story Point", "sprint story point rollup by epic".
---

# ADO Story Points by Epic

## Overview
Resolves a time reference to a concrete team iteration per project, pulls all
work items in that iteration, walks each User Story up the hierarchy
(`User Story` → `Feature` → `Epic` — this is the expected chain; a direct
`User Story` → `Epic` parent link is a fallback for process templates that
skip the Feature layer) and sums `Microsoft.VSTS.Scheduling.StoryPoints` per
Epic. Requires the `ado` MCP server (Azure DevOps MCP).

## Inputs
- **Projects**: list of names, e.g. `B2B Platform, MOD China`. Resolve each via
  `ado-core_list_projects` (`projectNameFilter`) to get the exact project name —
  user input may be partial/abbreviated (e.g. "B2B" could match multiple
  projects; confirm with the user if ambiguous).
- **Time**: one of
  - `当前迭代` / "current iteration/sprint"
  - `上个迭代` / "previous iteration/sprint"
  - a specific date (`YYYY-MM-DD`) → find the iteration whose
    `startDate <= date <= finishDate`
  - an explicit iteration name → match directly

## Workflow

1. **Resolve team** — call `ado-core_list_project_teams` for the project. If
   exactly one team, use it. If multiple, ask the user which team (story
   points and iterations are team-scoped in ADO).

2. **Resolve iteration**:
   | Time input | Tool call |
   |---|---|
   | current | `ado-work_list_team_iterations(project, team, timeframe="current")` → single result |
   | previous | `ado-work_list_team_iterations(project, team)` (no timeframe filter) to get all team iterations with `attributes.timeFrame` (`0`=past, `1`=current, `2`=future); sort by `startDate`; previous = the `timeFrame:0` iteration with the latest `startDate` among those before the `timeFrame:1` one |
   | specific date | `ado-work_list_iterations(project, depth=2)` → walk `children[].attributes.{startDate,finishDate}`; pick the node where the date falls in range |
   | named iteration | match by `name`/`path` from either tool above |

   If "previous iteration" has no prior iteration, or a date matches no
   iteration, report that clearly instead of guessing.

3. **Fetch work items in iteration** —
   `ado-wit_get_work_items_for_iteration(project, team, iterationId)`. This
   returns `workItemRelations` (source/target id pairs via
   `System.LinkTypes.Hierarchy-Forward`). Collect the **union of all unique
   ids** (both `source.id` and `target.id`, ignoring nulls).

4. **Batch-fetch details** — `ado-wit_get_work_items_batch_by_ids` with
   `fields: ["System.Id","System.Title","System.WorkItemType","System.Parent","Microsoft.VSTS.Scheduling.StoryPoints"]`.
   Chunk ids into groups of ≤200 per call. Build an `id → item` map.

5. **Filter to User Stories** — keep items where
   `System.WorkItemType == "User Story"`.

6. **Walk up to the Epic** for each story. Expect the chain
   `User Story` → `Feature` → `Epic`; always check `WorkItemType` at each hop
   rather than assuming a fixed depth:
   - If `Parent`'s `WorkItemType == "Feature"` (the expected/common case) →
     fetch that Feature's `System.Parent` (batch-fetch if not already in the
     map) and use it if it's an Epic.
   - Else if `Parent`'s `WorkItemType == "Epic"` directly → that's the Epic
     (fallback for templates without a Feature layer).
   - Cap the walk at 5 hops to avoid cycles; if no Epic is found, group under
     `(No Epic)`.
   - If a story has no `Parent` at all, also group under `(No Epic)`.

7. **Aggregate** — sum `Microsoft.VSTS.Scheduling.StoryPoints` (treat
   missing/blank as `0`, but note how many stories in each Epic lack points)
   per `(Epic title, project)`. If the same Epic has stories spread across
   multiple projects (an Epic can be shared/referenced across project
   backlogs), keep each project's total as its **own separate row** — do not
   merge them into one row.

8. **Repeat 1–7 for every project** in the input list, using the *same*
   resolved time reference (each project has its own iteration dates/ids even
   for "current sprint").

## Output Format

Produce a **single combined table** (not grouped/sectioned by project) with
columns `Epic Title | Project | Story Points`, sorted by **Epic Title**
(ascending). If one Epic has stories in more than one project, it appears as
multiple consecutive rows (one per project) since the sort key is the Epic
title. Example:

```
| Epic Title                             | Project      | Story Points |
|-----------------------------------------|--------------|-------------:|
| (No Epic)                               | B2B Platform |            1 |
| B2B Phase 2.1 - Official Launch版本     | B2B Platform |           12 |
| Impact Assessment                       | B2B Platform |            2 |
| Impact Assessment                       | MOD China    |            5 |
| Onboarding Revamp                       | MOD China    |            8 |
| **Total**                               |              |       **28** |
```

Before the table, state the resolved iteration name/date range used for each
project so the user can verify the correct sprint was used, e.g.:
`B2B Platform: Iteration 8 (2026-07-15 ~ 2026-07-28); MOD China: Iteration 5 (...)`.

## Common Mistakes
- Assuming `User Story.Parent` is always an Epic — the expected chain is
  `User Story` → `Feature` → `Epic`; always check `WorkItemType` at each hop
  before stopping instead of stopping at the first parent.
- Using `System.IterationPath` string matching instead of the team-scoped
  iteration id — different teams in the same project can have different
  current iterations.
- Forgetting that `wit_get_work_items_for_iteration` returns tasks/bugs/QA
  tasks too — must filter to `WorkItemType == "User Story"` before summing.
- Treating "previous iteration" as `currentIndex - 1` in the raw classification
  node list (which includes future iterations) instead of filtering by
  `timeFrame` first.
- Merging an Epic's rows across projects into one line — when the same Epic
  has stories in multiple projects, keep them as separate rows (grouped
  together by the sort, not summed together).
