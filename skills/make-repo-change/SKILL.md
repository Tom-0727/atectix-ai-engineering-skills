---
name: make-repo-change
description: Make changes to an existing repository's code, docs, configuration, or agent instructions (AGENTS.md, skills, prompts). Not for standalone operational tasks such as deployment, or tightening one skill's wording (use refine-skill-instructions).
---

# Make Repo Change

Make focused changes to an existing repository.

## Workflow

1. Understand and locate the problem by inspecting the relevant repository context, implementation, and constraints. Search the repository for other instances of the same problem and for every place that implements or describes the affected behavior, including documentation, configuration, and agent instructions.
2. Check the requested outcome and the scope of existing authorization. Proceed without asking again when a confirmed plan, an explicit instruction to proceed, or standing permission covers the change. Respect any required review or approval. A broad goal alone does not authorize edits.
3. If approval is still needed or a material decision is unresolved, summarize the problem and location, expected behavior, proposed change, and what it removes. Ask for the missing decision and wait before making the affected edits.
4. Implement the smallest complete change within scope. Verify the result, commit only your changes when permitted, and briefly report the outcome and what was removed.

If new evidence or a user correction changes the problem or expected behavior, check all affected instances and reassess authorization together. Ask only about decisions outside the agreed scope or still unresolved. Choose routine implementation details independently.

## Complete change

A change is complete when nothing it supersedes or leaves unused remains:

- Replace or delete the superseded code, documentation, configuration, and instructions instead of adding the new version alongside them, and delete the code and configuration the change leaves unused.
- Keep no compatibility aliases, branches that preserve the old behavior, or optional modes for anything the change replaces or the user rejects.
- When the affected fact or rule is stated in several places, keep one authoritative statement and make the others refer to it.
- Before committing, remove the drafts, scratch files, and other intermediate artifacts produced during the work.
- Before reporting, search for the old names and wording to confirm they are gone.
