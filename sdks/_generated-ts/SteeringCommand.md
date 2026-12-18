
# SteeringCommand


## Properties

Name | Type
------------ | -------------
`turnId` | string
`userMessageId` | string
`executionId` | string
`action` | string
`messageIds` | Array&lt;string&gt;

## Example

```typescript
import type { SteeringCommand } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "turnId": null,
  "userMessageId": null,
  "executionId": null,
  "action": null,
  "messageIds": null,
} satisfies SteeringCommand

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SteeringCommand
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


