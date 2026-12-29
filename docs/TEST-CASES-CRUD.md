# Student CRUD regression test cases

| Area | Test | Expected result |
|---|---|---|
| Create | Save a valid student | One new row appears |
| Create | Save with a blank name | Save is blocked with feedback |
| Create | Reuse an existing roll number | Duplicate is rejected |
| Read | Reload the page | Saved records are restored |
| Update | Change a student's course | Only that student is updated |
| Update | Edit marks to a valid number | Updated marks are displayed |
| Delete | Cancel a delete confirmation | Record remains unchanged |
| Delete | Confirm deletion | Record is removed |
| Search | Search by roll number | Matching student is shown |
| Export | Export records | CSV contains current records |

Run each case with at least two records so accidental updates to the wrong row are visible. Repeat persistence checks after a browser refresh.
