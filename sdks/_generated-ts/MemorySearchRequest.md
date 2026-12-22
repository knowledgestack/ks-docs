
# MemorySearchRequest


## Properties

Name | Type
------------ | -------------
`threadId` | string
`messageId` | string
`query` | string
`limit` | number
`continuation` | string

## Example

```typescript
import type { MemorySearchRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "threadId": null,
  "messageId": null,
  "query": null,
  "limit": null,
  "continuation": null,
} satisfies MemorySearchRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as MemorySearchRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


