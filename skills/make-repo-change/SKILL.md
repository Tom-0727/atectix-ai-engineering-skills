---
name: make-repo-change
description: Make changes to an existing repository's code, docs, configuration, or agent instructions (AGENTS.md, skills, prompts). Not for standalone operational tasks such as deployment, or tightening one skill's wording (use refine-skill-instructions).
---

# Make Repo Change

Make focused changes to an existing repository.

## Workflow

1. Understand and locate the problem by inspecting the relevant repository context, implementation, and constraints. Search the repository for other instances of the same problem and for every place that implements or describes the affected behavior, including documentation, configuration, and agent instructions.
2. Before editing, agree with the user on the problem, expected behavior, and approach. Skip repeat confirmation when the change is already explicitly authorized. If the work goes beyond that scope, realign before proceeding.
3. Implement the smallest complete change. Verify the result, commit only your changes when permitted, and briefly report the outcome and what was removed.

When the user corrects one instance, check all instances of the same problem.

## Complete change

A change is complete when nothing it supersedes or leaves unused remains:

- Replace or delete the superseded code, documentation, configuration, and instructions instead of adding the new version alongside them, and delete the code and configuration the change leaves unused.
- Keep no compatibility aliases, branches that preserve the old behavior, or optional modes for anything the change replaces or the user rejects.
- Write updated code comments, documentation, and instructions in the present state—describe what currently applies without edit traces or contrast with what was replaced (e.g., avoid "no longer...", "previously...", "changed from..."). Put what changed in the commit message or your report to the user, not in the maintained files.
- When the affected fact or rule is stated in several places, keep one authoritative statement and make the others refer to it.
- Before committing, remove the drafts, scratch files, and other intermediate artifacts produced during the work.
- Before reporting, search for the old names and wording to confirm they are gone.
