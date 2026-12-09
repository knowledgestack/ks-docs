
# FinalizeChatTurnRequest


## Properties

Name | Type
------------ | -------------
`userMessageId` | string
`outcome` | string
`outputLanguage` | [SupportedLanguage](SupportedLanguage.md)
`workflowRunId` | string

## Example

```typescript
import type { FinalizeChatTurnRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "userMessageId": null,
  "outcome": null,
  "outputLanguage": null,
  "workflowRunId": null,
} satisfies FinalizeChatTurnRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FinalizeChatTurnRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


