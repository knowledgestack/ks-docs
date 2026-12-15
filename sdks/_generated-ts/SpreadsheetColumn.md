
# SpreadsheetColumn

One landed column: where it sits in the range and what it becomes.

## Properties

Name | Type
------------ | -------------
`position` | number
`columnName` | string
`headerLabel` | string
`columnType` | [SpreadsheetColumnType](SpreadsheetColumnType.md)

## Example

```typescript
import type { SpreadsheetColumn } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "position": null,
  "columnName": null,
  "headerLabel": null,
  "columnType": null,
} satisfies SpreadsheetColumn

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SpreadsheetColumn
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


