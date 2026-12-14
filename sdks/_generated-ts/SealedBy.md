
# SealedBy

The approved item (folder, document or workflow run) sealing the request.  Or the run output whose live published copy seals it; unpublishing that output lifts the seal.

## Properties

Name | Type
------------ | -------------
`name` | string
`pathPartId` | string

## Example

```typescript
import type { SealedBy } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "pathPartId": null,
} satisfies SealedBy

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SealedBy
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


