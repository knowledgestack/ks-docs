
# UpdateMemoryRequest


## Properties

Name | Type
------------ | -------------
`threadId` | string
`messageId` | string
`operationId` | string
`revision` | number
`text` | string
`links` | [Array&lt;MemoryLinkInput&gt;](MemoryLinkInput.md)
`visibility` | [MemoryVisibility](MemoryVisibility.md)

## Example

```typescript
import type { UpdateMemoryRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "threadId": null,
  "messageId": null,
  "operationId": null,
  "revision": null,
  "text": null,
  "links": null,
  "visibility": null,
} satisfies UpdateMemoryRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateMemoryRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


