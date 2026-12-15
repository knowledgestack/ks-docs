
# LandSpreadsheetTableRequest

A recipe: which cells of which sheet of a document become a table.

## Properties

Name | Type
------------ | -------------
`documentId` | string
`name` | string
`sheetName` | string
`cellRange` | string
`headerRows` | number
`footerRows` | number
`columns` | [Array&lt;SpreadsheetColumnRequest&gt;](SpreadsheetColumnRequest.md)

## Example

```typescript
import type { LandSpreadsheetTableRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "documentId": null,
  "name": null,
  "sheetName": null,
  "cellRange": null,
  "headerRows": null,
  "footerRows": null,
  "columns": null,
} satisfies LandSpreadsheetTableRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LandSpreadsheetTableRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


