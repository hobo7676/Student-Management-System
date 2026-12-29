# Student record validation rules

## Required fields
- Student name must contain non-whitespace characters.
- Roll number must be present and unique across saved records.
- Course must be selected or entered before saving.
- Marks must be numeric and within the application's supported range.

## Validation behaviour
1. Trim leading and trailing whitespace from text fields.
2. Reject duplicate roll numbers without replacing the existing student.
3. Reject non-numeric marks and values outside the allowed range.
4. Keep form values available so the user can correct an error.
5. Show clear feedback next to the field that needs attention.

## Regression checks
- A valid student can be created and remains after refresh.
- A duplicate roll number is rejected.
- Empty and whitespace-only names are rejected.
- Editing a student does not create a duplicate record.
- Deleting a student updates the list and summary counts.
