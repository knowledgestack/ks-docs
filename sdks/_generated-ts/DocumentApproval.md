
# DocumentApproval

The last approval transition on a document.

## Properties

Name | Type
------------ | -------------
`status` | [PathPartApprovalDecision](PathPartApprovalDecision.md)
`reviewer` | [UserInfo](UserInfo.md)
`reviewedAt` | Date

## Example

```typescript
import type { DocumentApproval } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "status": null,
  "reviewer": null,
  "reviewedAt": null,
} satisfies DocumentApproval

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DocumentApproval
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


