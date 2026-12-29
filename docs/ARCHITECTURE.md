# Application architecture

## Overview
The Student Management System is a browser-based application. The interface collects student details, application logic validates and transforms records, and browser local storage persists the record collection.

## Main data flow
1. The user submits the student form.
2. Input values are normalized and validated.
3. A create or update operation changes the in-memory record collection.
4. The updated collection is serialized to local storage.
5. The interface re-renders the list, filters, and summary values.

## Data integrity
- Use a stable record identifier for edits and deletes.
- Treat roll number as a unique business identifier.
- Keep display filtering separate from the stored collection.
- Recalculate summaries from the current source records.

## Limitations
Browser local storage is scoped to the browser profile and device. It is not a multi-user database or a substitute for server-side backups.
