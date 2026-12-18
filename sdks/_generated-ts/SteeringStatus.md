
# SteeringStatus


## Properties

Name | Type
------------ | -------------
`turnId` | string
`status` | string
`reason` | [SteeringFailureReason](SteeringFailureReason.md)

## Example

```typescript
import type { SteeringStatus } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "turnId": null,
  "status": null,
  "reason": null,
} satisfies SteeringStatus

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SteeringStatus
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


