# SpreadsheetTableStatus

Where the landing of a recipe stands.  PENDING: a landing has been asked for or has begun, and has not reported. LANDED: the last attempt put its rows in the table. STALE: the source file no longer fits the recipe (a header moved, a cell stopped converting, a cap was passed). FAILED: the last landing gave up for a reason that is not the file's (the database, the object store or the API stayed unreachable, or the source file is missing); a refresh tries again.  Only LANDED rows are served, and only while they are those of the document's active version and source file. In every other state the table's rows are whatever an earlier attempt left.

## Enum

* `PENDING` (value: `'PENDING'`)

* `LANDED` (value: `'LANDED'`)

* `STALE` (value: `'STALE'`)

* `FAILED` (value: `'FAILED'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


