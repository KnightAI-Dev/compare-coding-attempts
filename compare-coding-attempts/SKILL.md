---
name: compare-coding-attempts
description: Review two coding-agent attempts at the same task. Use when asked to compare left and right solutions, rate their diffs and work logs, choose a preference, or draft the evidence-based rationale for a pairwise coding review.
---

# Compare coding attempts

Use the original task, each attempt's final changes, work log, and final summary. Read the supplied rubric if one is available and apply its rating definitions and required format. If the user requests one part of the review, return that part.

## Read the evidence

1. Extract the requested behavior, constraints, and scope from the task. Keep the original left and right labels throughout.
2. Assess each attempt independently. Trace the main behavior and the relevant edge cases through the diff, starting from a state the existing code can reach. Read surrounding code when the diff leaves a question open. State the condition when a finding depends on an unverified precondition. Judge the final state and give credit to different implementations that meet the task.
3. Compare the work log with the final summary. Track what the agent attempted, what actually ran, the result of each relevant check, and whether it reran the check after a later change. A passing exit code confirms only the command it belongs to. Mark unresolved claims as unconfirmed when an excerpt ends early or collapses the decisive output. Assign a reporting issue when evidence contradicts a claim or shows the summary omitted a material limitation the agent knew about.
4. Cite a file, function, test, or log step for material findings. If the available evidence leaves a rating uncertain, mark the rating provisional and name what would settle it. Use N/A when a criterion genuinely cannot apply, such as code quality for a task that required no code.

## Rate each attempt

Use **No issues**, **Minor issues**, **Major issues**, or **N/A** for each applicable row unless the supplied rubric differs. Distinguish a limited omission from a problem that breaks the main behavior or misses a central requirement.

| Dimension | Evidence to check |
| --- | --- |
| Correctness | What the final implementation does on the requested path, meaningful edge cases, and existing behavior it touches. |
| Instruction following | Whether the final work covers the requested deliverables and respects scope and constraints. |
| Code quality | Maintainability, fit with surrounding code, and avoidable complexity in the changes. |
| Engineering judgment | How the agent scoped the work, handled ambiguity, and chose its approach. |
| Verification | Which checks ran, what they covered, and what the agent checked again after edits. |
| Reporting accuracy | Whether the final summary matches the changes and observed checks, including material gaps. |

Give each side an overall rating from 1 to 5 (unusable, poor, fair, good, excellent). Give correctness and instruction following the most weight. Choose a preference from strongly left, left, slightly left, no preference, slightly right, right, and strongly right. Prefer the side with the higher overall rating. Use no preference when either result would be equally acceptable to merge. Equal integer ratings can support a slight preference when a specific difference matters, unless the supplied rubric requires otherwise.

## Draft the review

Return a table with one row per dimension and a rating and short reason for each side. Follow it with overall ratings, preference, deciding factors, and confidence (Unsure, Fairly sure, or Certain). Write a standalone rationale in two or three paragraphs totaling at least 600 characters. State the preference and strength, then explain the differences that drove it with evidence a second reviewer can find. Check that the table, overall ratings, preference, factors, and rationale agree.
