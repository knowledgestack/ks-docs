
# PathPartApprovalState

Approval state on any path_part.  ``rejected`` is shown as \"Changes requested\": a reviewer asked for changes. It does not seal the item; a writer re-requests review once they are made.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { PathPartApprovalState } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
} satisfies PathPartApprovalState

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PathPartApprovalState
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


