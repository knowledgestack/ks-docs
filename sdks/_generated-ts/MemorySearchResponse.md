
# MemorySearchResponse


## Properties

Name | Type
------------ | -------------
`items` | [Array&lt;MemoryEntry&gt;](MemoryEntry.md)
`continuation` | string
`pageStart` | string

## Example

```typescript
import type { MemorySearchResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "items": null,
  "continuation": null,
  "pageStart": null,
} satisfies MemorySearchResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as MemorySearchResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


