# Security review notes

## Data handling
- Treat all form values and stored values as untrusted input.
- Render user-provided text as text rather than executable HTML.
- Validate numeric marks before calculations.
- Avoid exposing unnecessary student details in exports.
- Neutralize spreadsheet formula-like values in CSV output.

## Browser storage
Local storage is accessible to scripts running on the same origin and is not encrypted by this application. Do not store passwords, authentication tokens, or highly sensitive student information there.

## Review checklist
- [ ] Test unusual characters in every text field.
- [ ] Confirm invalid numeric input is rejected.
- [ ] Inspect CSV output for formula injection risks.
- [ ] Avoid logging student records unnecessarily.
