# Student CSV export format

## Expected columns
The export should include the student fields represented by the current application: identifier, name, roll number, course, and marks.

## Formatting guidance
- Use a consistent header row.
- Quote fields containing commas, quotes, or line breaks.
- Escape an embedded quote by doubling it.
- Export the current records, not only the currently visible filtered subset unless the UI explicitly says so.
- Treat exported values as data; spreadsheet formula-like values should be neutralized.

## Verification
Create records with commas and quotation marks in text fields, export them, and open the result in a text editor and spreadsheet application. Confirm that columns remain aligned.
