
# SteerThreadRequest


## Properties

Name | Type
------------ | -------------
`expectedTurnId` | string
`clientRequestId` | string
`inputText` | string

## Example

```typescript
import type { SteerThreadRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "expectedTurnId": null,
  "clientRequestId": null,
  "inputText": null,
} satisfies SteerThreadRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SteerThreadRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


