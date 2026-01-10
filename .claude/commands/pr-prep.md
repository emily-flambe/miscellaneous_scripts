---
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Prepare Pull Request

Run verification checks, stage changes, and prepare for PR submission.

## Instructions

1. Check current status:
   ```bash
   git status
   git diff --stat
   ```

2. Review changes for issues:
   - Check for debug/print statements that should be removed
   - Verify no sensitive data is being committed
   - Ensure files are properly formatted

3. Run Python syntax check on modified scripts:
   ```bash
   python -m py_compile <modified_scripts>
   ```

4. If any scripts have dependencies, verify they're documented in README.md

5. Stage all changes:
   ```bash
   git add -A
   ```

6. Generate a descriptive commit message based on the changes

7. Show summary:
   - Files changed
   - Suggested commit message
   - Any warnings or concerns
