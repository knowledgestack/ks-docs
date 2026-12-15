
# SpreadsheetColumnRequest

One column to land. The server derives the physical name from the header.

## Properties

Name | Type
------------ | -------------
`position` | number
`headerLabel` | string
`columnType` | [SpreadsheetColumnType](SpreadsheetColumnType.md)

## Example

```typescript
import type { SpreadsheetColumnRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "position": null,
  "headerLabel": null,
  "columnType": null,
} satisfies SpreadsheetColumnRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SpreadsheetColumnRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


