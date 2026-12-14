
# PublishedCopy

A live published copy of a run output that a permanent delete would cut loose.

## Properties

Name | Type
------------ | -------------
`documentId` | string
`name` | string
`folderPath` | string
`outputName` | string

## Example

```typescript
import type { PublishedCopy } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "documentId": null,
  "name": null,
  "folderPath": null,
  "outputName": null,
} satisfies PublishedCopy

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PublishedCopy
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


