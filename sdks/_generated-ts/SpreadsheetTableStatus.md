
# SpreadsheetTableStatus

Where the landing of a recipe stands.  PENDING: a landing has been asked for or has begun, and has not reported. LANDED: the last attempt put its rows in the table. STALE: the source file no longer fits the recipe (a header moved, a cell stopped converting, a cap was passed). FAILED: the last landing gave up for a reason that is not the file\'s (the database, the object store or the API stayed unreachable, or the source file is missing); a refresh tries again.  Only LANDED rows are served, and only while they are those of the document\'s active version and source file. In every other state the table\'s rows are whatever an earlier attempt left.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { SpreadsheetTableStatus } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
} satisfies SpreadsheetTableStatus

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SpreadsheetTableStatus
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


