
# SaveTurnResponsesRequest

Checkpoint or finalize the response rows owned by a turn.

## Properties

Name | Type
------------ | -------------
`turnId` | string
`responses` | [Array&lt;AssistantResponseItem&gt;](AssistantResponseItem.md)
`mode` | string
`write` | [TurnResponseWrite](TurnResponseWrite.md)
`discardedMessageIds` | Array&lt;string&gt;
`notice` | [ThreadMessageContent](ThreadMessageContent.md)

## Example

```typescript
import type { SaveTurnResponsesRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "turnId": null,
  "responses": null,
  "mode": null,
  "write": null,
  "discardedMessageIds": null,
  "notice": null,
} satisfies SaveTurnResponsesRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SaveTurnResponsesRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


