
# NotificationResponse

One inbox notification, rendered for its reader.  The title, message and link come from the server in the reader\'s language, so a new notification type needs no client release.

## Properties

Name | Type
------------ | -------------
`id` | string
`notificationType` | string
`subject` | [NotificationSubjectResponse](NotificationSubjectResponse.md)
`title` | string
`message` | string
`detail` | string
`link` | string
`isRead` | boolean
`readAt` | Date
`createdAt` | Date

## Example

```typescript
import type { NotificationResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "notificationType": null,
  "subject": null,
  "title": null,
  "message": null,
  "detail": null,
  "link": null,
  "isRead": null,
  "readAt": null,
  "createdAt": null,
} satisfies NotificationResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as NotificationResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


