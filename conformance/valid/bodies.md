# ISSUES

## Features
- [ ] [F001] Export the report as CSV
  Goal:
  An accountant can open the report in a spreadsheet.

  Requirements:
  - Export the rows that the current filter shows.
    - Keep the order of the rows.
  - Keep the column order of the page.

  Deliverables:
  The export button and its help text.

  Validation:
  - `make test-export` passes.
- [ ] [F002] Export the report as JSON
