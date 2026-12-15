
# NotificationCategoryResponse


## Properties

Name | Type
------------ | -------------
`key` | string
`label` | [LocalizedTextResponse](LocalizedTextResponse.md)
`types` | [Array&lt;NotificationTypeResponse&gt;](NotificationTypeResponse.md)

## Example

```typescript
import type { NotificationCategoryResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "key": null,
  "label": null,
  "types": null,
} satisfies NotificationCategoryResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NotificationCategoryResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


