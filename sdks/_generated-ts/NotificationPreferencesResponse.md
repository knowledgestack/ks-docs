
# NotificationPreferencesResponse

The settings catalog and the caller\'s effective choices.  A channel delivers a notification only when it is on at ``\'*\'``, at the type\'s category and at the type. ``channels`` lists only channels this deployment can deliver. Labels come in every supported language, so a new type or category needs no client change.

## Properties

Name | Type
------------ | -------------
`channels` | [Array&lt;NotificationChannelResponse&gt;](NotificationChannelResponse.md)
`categories` | [Array&lt;NotificationCategoryResponse&gt;](NotificationCategoryResponse.md)
`preferences` | [Array&lt;NotificationPreferenceResponse&gt;](NotificationPreferenceResponse.md)

## Example

```typescript
import type { NotificationPreferencesResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "channels": null,
  "categories": null,
  "preferences": null,
} satisfies NotificationPreferencesResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NotificationPreferencesResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


