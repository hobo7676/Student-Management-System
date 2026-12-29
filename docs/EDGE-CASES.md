# Edge-case checklist

- Two students have similar names but different roll numbers.
- A roll number contains leading or trailing spaces.
- A user submits a form twice quickly.
- The record list is empty.
- A search query has no matches.
- A saved record contains punctuation in its name.
- Stored JSON is missing or malformed.
- A user edits a record while a filter is active.

For each case, verify that the interface remains usable and that unrelated records are not changed.
