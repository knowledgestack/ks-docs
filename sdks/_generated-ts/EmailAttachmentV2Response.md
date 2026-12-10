
# EmailAttachmentV2Response


## Properties

Name | Type
------------ | -------------
`documentId` | string
`documentVersionId` | string
`pathPartId` | string
`name` | string
`documentType` | [DocumentType](DocumentType.md)
`createdAt` | Date

## Example

```typescript
import type { EmailAttachmentV2Response } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "documentId": null,
  "documentVersionId": null,
  "pathPartId": null,
  "name": null,
  "documentType": null,
  "createdAt": null,
} satisfies EmailAttachmentV2Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EmailAttachmentV2Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


