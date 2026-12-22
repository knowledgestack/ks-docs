
# MemoryEntry


## Properties

Name | Type
------------ | -------------
`id` | string
`revision` | number
`visibility` | [MemoryVisibility](MemoryVisibility.md)
`text` | string
`needsVerification` | boolean
`sources` | [Array&lt;MemorySource&gt;](MemorySource.md)

## Example

```typescript
import type { MemoryEntry } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "revision": null,
  "visibility": null,
  "text": null,
  "needsVerification": null,
  "sources": null,
} satisfies MemoryEntry

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as MemoryEntry
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


