
# AssistantResponseItem


## Properties

Name | Type
------------ | -------------
`messageId` | string
`content` | [ThreadMessageContent](ThreadMessageContent.md)
`details` | [ThreadMessageDetails](ThreadMessageDetails.md)

## Example

```typescript
import type { AssistantResponseItem } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "messageId": null,
  "content": null,
  "details": null,
} satisfies AssistantResponseItem

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AssistantResponseItem
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


