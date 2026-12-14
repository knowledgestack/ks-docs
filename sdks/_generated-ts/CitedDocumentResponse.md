
# CitedDocumentResponse

A document the requested version cites, and whether it has changed since.

## Properties

Name | Type
------------ | -------------
`documentId` | string
`name` | string
`materializedPath` | string
`documentType` | [DocumentType](DocumentType.md)
`citationCount` | number
`newerVersionAvailable` | boolean
`citedTextEdited` | boolean

## Example

```typescript
import type { CitedDocumentResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "documentId": null,
  "name": null,
  "materializedPath": null,
  "documentType": null,
  "citationCount": null,
  "newerVersionAvailable": null,
  "citedTextEdited": null,
} satisfies CitedDocumentResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CitedDocumentResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


