---
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# Create New Utility Script

Create a new standalone Python utility script based on requirements.

## Arguments

$ARGUMENTS should describe what the script should do.

## Instructions

1. Understand the requirements from the description

2. Create the script with this structure:
   ```python
   #!/usr/bin/env python3
   """
   Script Name
   Brief description of what this script does.
   """

   import sys
   # other imports...

   def main():
       """Command-line interface."""
       if len(sys.argv) < 2:
           print("Usage: python script_name.py <args>")
           sys.exit(1)
       # implementation...

   if __name__ == "__main__":
       main()
   ```

3. Follow patterns from existing scripts (e.g., `split_pdf_chapters.py`):
   - Use type hints
   - Include docstrings
   - Handle errors gracefully
   - Print helpful messages

4. Update README.md with:
   - Script name and description
   - Dependencies (if any)
   - Usage examples

5. Test the script manually if possible

6. Commit the changes:
   ```bash
   git add -A
   git commit -m "Add <script_name>.py: <brief description>"
   ```
