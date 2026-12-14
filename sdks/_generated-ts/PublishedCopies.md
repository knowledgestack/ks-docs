
# PublishedCopies

The live published copies a permanent delete would cut loose from their runs.

## Properties

Name | Type
------------ | -------------
`copies` | [Array&lt;PublishedCopy&gt;](PublishedCopy.md)
`total` | number
`unreadable` | number

## Example

```typescript
import type { PublishedCopies } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "copies": null,
  "total": null,
  "unreadable": null,
} satisfies PublishedCopies

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PublishedCopies
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


