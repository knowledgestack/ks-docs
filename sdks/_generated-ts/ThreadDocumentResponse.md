
# ThreadDocumentResponse


## Properties

Name | Type
------------ | -------------
`documentId` | string
`documentVersionId` | string
`name` | string
`documentType` | [DocumentType](DocumentType.md)
`messageId` | string
`usedAt` | Date

## Example

```typescript
import type { ThreadDocumentResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "documentId": null,
  "documentVersionId": null,
  "name": null,
  "documentType": null,
  "messageId": null,
  "usedAt": null,
} satisfies ThreadDocumentResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ThreadDocumentResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


