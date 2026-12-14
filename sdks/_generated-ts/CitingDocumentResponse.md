
# CitingDocumentResponse

A document whose versions cite the requested document.

## Properties

Name | Type
------------ | -------------
`documentId` | string
`name` | string
`materializedPath` | string
`documentType` | [DocumentType](DocumentType.md)
`citingVersionNumbers` | Array&lt;number&gt;
`currentVersionCites` | boolean

## Example

```typescript
import type { CitingDocumentResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "documentId": null,
  "name": null,
  "materializedPath": null,
  "documentType": null,
  "citingVersionNumbers": null,
  "currentVersionCites": null,
} satisfies CitingDocumentResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CitingDocumentResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


