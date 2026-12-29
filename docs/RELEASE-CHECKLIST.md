Student Management System — Release Checklist

## Before release
- [ ] Add a student with valid details.
- [ ] Reject marks outside the 0–100 range.
- [ ] Reject duplicate roll numbers regardless of letter casing.
- [ ] Edit a student and verify the record is not duplicated.
- [ ] Delete a student and verify summary metrics recalculate.
- [ ] Check search, course filtering, and sorting together.
- [ ] Export CSV and inspect special characters and formula-like values.
- [ ] Refresh the browser and verify local records persist.
- [ ] Test keyboard navigation and a narrow viewport.

## Known limitation
Data is stored in the current browser profile. It is not synchronized between devices and can be removed when browser site data is cleared.