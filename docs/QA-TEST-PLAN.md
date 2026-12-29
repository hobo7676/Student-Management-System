Student Management System — QA Test Plan

## Student records
- Add a student with valid name, roll number, course, and marks; verify the row and summary cards update.
- Try marks below 0, above 100, and non-numeric input; verify the form rejects invalid values.
- Add two students with the same roll number using different letter casing; verify the duplicate is rejected.
- Edit a record and confirm its roll number and marks update without creating a second row.
- Delete a record and verify totals, average, topper, and visible rows recalculate.

## Search and filters
- Search by a partial name, roll number, and course.
- Select a course filter, then change the search term; verify both filters apply together.
- Sort by marks and by name; verify ordering is correct.
- Clear filters and verify all records return.

## Export and persistence
- Refresh the page and verify saved records remain.
- Export CSV and open it in a spreadsheet; verify commas, quotes, and special characters remain valid.
- Use a value beginning with `=`, `+`, `-`, or `@` and verify the exported cell is treated as text, not a spreadsheet formula.
- Verify an empty student list still exports a header row.

## Environment
Run these checks in a modern browser with JavaScript and localStorage enabled. Clear the app's localStorage key between isolated test runs.