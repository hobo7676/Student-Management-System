# Student Management System deployment checklist

## Before publishing
- [ ] Verify create, read, update, and delete flows.
- [ ] Check roll-number handling.
- [ ] Test search and filtering with empty and populated data.
- [ ] Export a CSV and inspect its headings and values.
- [ ] Check desktop and mobile layouts.
- [ ] Confirm labels and controls are keyboard usable.
- [ ] Test persistence after refreshing the browser.

## Release
- [ ] Publish the intended branch.
- [ ] Open the deployed URL in a fresh browser session.
- [ ] Verify no console errors block core interactions.
- [ ] Record known limitations, including browser-local storage scope.

## After release
- [ ] Collect user feedback.
- [ ] Re-test validation and storage after fixes.
