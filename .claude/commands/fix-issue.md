---
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - WebFetch
---

# Fix GitHub Issue

Fix the GitHub issue specified by number.

## Instructions

1. Fetch the issue details:
   ```bash
   gh issue view $ARGUMENTS --json title,body,labels,comments
   ```

2. Understand the issue requirements and acceptance criteria

3. Investigate the relevant code:
   - Find related files
   - Understand current behavior
   - Identify what needs to change

4. Implement the fix:
   - Make minimal, targeted changes
   - Follow existing code patterns
   - Test manually if applicable

5. Verify the fix addresses the issue requirements

6. Stage and commit with a message referencing the issue:
   ```bash
   git add -A
   git commit -m "Fix #$ARGUMENTS: <brief description>"
   ```
