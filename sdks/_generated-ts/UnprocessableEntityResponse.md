
# UnprocessableEntityResponse

A 422 body. \'detail\' is a list of field errors when the request fails schema validation, and a sentence when the service refuses a request that parsed; \'code\' is \'unprocessable_entity\' for both.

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
import type { UnprocessableEntityResponse } from '@knowledge-stack/ksapi'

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
} satisfies UnprocessableEntityResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UnprocessableEntityResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


