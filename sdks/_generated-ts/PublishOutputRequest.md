
# PublishOutputRequest

Body for ``POST /v1/workflow-runs/{run_id}/outputs/{document_id}/publish``.

## Properties

Name | Type
------------ | -------------
`folderId` | string

## Example

```typescript
import type { PublishOutputRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "folderId": null,
} satisfies PublishOutputRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PublishOutputRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


