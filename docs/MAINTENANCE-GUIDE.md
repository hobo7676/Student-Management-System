# Maintenance guide

## Routine checks
- Verify that create, edit, delete, search, and export still work.
- Check browser console output after changes.
- Test with an empty dataset and a larger sample dataset.
- Confirm local-storage parsing handles missing or malformed values safely.

## Before changing storage
1. Identify the current storage key and record shape.
2. Decide how older records will be migrated.
3. Preserve a recoverable copy of user data where possible.
4. Test migration using a copy of representative records.

## Troubleshooting
If records appear missing, check the same browser profile and origin first. Clearing browser storage can permanently remove locally saved records.
