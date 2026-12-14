
# PublicationLink

A run output and the copy published from it, seen from one side.  On a copy (``published_from``) the other side is its run output; on an output (``published_to``) it is the live copy. Either side stays editable, so each flag says whether that side moved on after publishing. Edits to the chunks of an existing version do not count.

## Properties

Name | Type
------------ | -------------
`publishedAt` | Date
`documentId` | string
`materializedPath` | string
`workflowRunId` | string
`workflowRunName` | string
`workflowDefinitionId` | string
`workflowDefinitionName` | string
`copyEdited` | boolean

## Example

```typescript
import type { PublicationLink } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "publishedAt": null,
  "documentId": null,
  "materializedPath": null,
  "workflowRunId": null,
  "workflowRunName": null,
  "workflowDefinitionId": null,
  "workflowDefinitionName": null,
  "copyEdited": null,
} satisfies PublicationLink

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PublicationLink
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


