# Backup and Restore

## Purpose
Project-specific operating guidance for maintainers and contributors.

## Procedure and checks
The application stores records in browser local storage, scoped to a browser profile and device. Export CSV regularly, save it privately, include an export date in the filename, and verify row count. Treat CSV as a report unless an import feature is implemented and tested. Clearing browser data can remove records. A future import should preview, validate, detect duplicates, and support rollback.

## Review
Revisit this guidance whenever the relevant application behavior changes. Document checks actually performed; do not imply that an unrun test has passed.
