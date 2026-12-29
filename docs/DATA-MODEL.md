Student Management System — Data Model

## Student record
Each student is stored as an object with these fields:

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Stable record identifier used by edit and delete actions |
| `name` | string | Student's display name |
| `roll` | string | Student roll number; uniqueness is checked without case sensitivity |
| `course` | string | Course or department label |
| `marks` | number | Numeric marks from 0 through 100 |

## Storage
Records are serialized as JSON in browser localStorage under `student-manager-records-v1`. The application catches malformed JSON during initial loading and falls back to an empty list.

## Derived values
Grade is calculated from marks at render time. Average, record count, and topper are also derived from the current in-memory list; they are not stored separately, avoiding stale summary values.

## Future considerations
A production version should move records to an authenticated server, validate data on the server, and define a formal grading scale with the institution.