# Student data dictionary

| Field | Meaning | Validation guidance |
|---|---|---|
| id | Internal record identifier | Stable and unique |
| name | Student's display name | Non-empty after trimming |
| roll | College roll number | Required and unique |
| course | Course or programme | Non-empty |
| marks | Recorded marks | Numeric and within configured range |

## Storage notes
Records are stored as a JSON collection under the application's local-storage key. Keep field names consistent between form handling, rendering, editing, and CSV export.

## Change management
When introducing a new field, define its default for older records and update create, edit, display, and export flows together.
