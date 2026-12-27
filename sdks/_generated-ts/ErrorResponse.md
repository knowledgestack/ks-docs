
# ErrorResponse

Standard error body returned for every non-2xx response.

## Properties

Name | Type
------------ | -------------
`detail` | string
`code` | string
`requestId` | string
`entitlement` | [EntitlementError](EntitlementError.md)
`seats` | [SeatsError](SeatsError.md)
`scheduledChange` | [ScheduledChange](ScheduledChange.md)
`sealedBy` | [SealedBy](SealedBy.md)
`publishedCopies` | [PublishedCopies](PublishedCopies.md)
`currentVersionId` | string
`outputsDigest` | string
`draftConflict` | [DraftConflict](DraftConflict.md)

## Example

```typescript
import type { ErrorResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "detail": null,
  "code": null,
  "requestId": null,
  "entitlement": null,
  "seats": null,
  "scheduledChange": null,
  "sealedBy": null,
  "publishedCopies": null,
  "currentVersionId": null,
  "outputsDigest": null,
  "draftConflict": null,
} satisfies ErrorResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ErrorResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


