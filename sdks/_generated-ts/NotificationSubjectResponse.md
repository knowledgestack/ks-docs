
# NotificationSubjectResponse

What a notification is about, in one shape for every kind of subject.

## Properties

Name | Type
------------ | -------------
`type` | [PartType](PartType.md)
`id` | string
`name` | string
`isTrashed` | boolean

## Example

```typescript
import type { NotificationSubjectResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "id": null,
  "name": null,
  "isTrashed": null,
} satisfies NotificationSubjectResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NotificationSubjectResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


