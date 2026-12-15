
# SpreadsheetTableResponse

A landed table: where its rows come from and whether they are current.

## Properties

Name | Type
------------ | -------------
`id` | string
`dataSourceId` | string
`name` | string
`tableName` | string
`documentId` | string
`documentVersionId` | string
`status` | [SpreadsheetTableStatus](SpreadsheetTableStatus.md)
`statusDetail` | string
`current` | boolean
`sheetName` | string
`cellRange` | string
`headerRows` | number
`footerRows` | number
`columns` | [Array&lt;SpreadsheetColumn&gt;](SpreadsheetColumn.md)

## Example

```typescript
import type { SpreadsheetTableResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "dataSourceId": null,
  "name": null,
  "tableName": null,
  "documentId": null,
  "documentVersionId": null,
  "status": null,
  "statusDetail": null,
  "current": null,
  "sheetName": null,
  "cellRange": null,
  "headerRows": null,
  "footerRows": null,
  "columns": null,
} satisfies SpreadsheetTableResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SpreadsheetTableResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


