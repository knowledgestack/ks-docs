
# EmailMessageV2DetailResponse


## Properties

Name | Type
------------ | -------------
`partType` | string
`id` | string
`pathPartId` | string
`parentPathPartId` | string
`materializedPath` | string
`tenantId` | string
`name` | string
`externalMessageId` | string
`externalSourceFolder` | string
`sentAt` | Date
`receivedAt` | Date
`preview` | string
`ingestionState` | [MailIngestionState](MailIngestionState.md)
`title` | string
`sender` | string
`recipients` | Array&lt;string&gt;
`ccRecipients` | Array&lt;string&gt;
`bccRecipients` | Array&lt;string&gt;
`attachments` | [Array&lt;EmailAttachmentV2Response&gt;](EmailAttachmentV2Response.md)
`owner` | [UserInfo](UserInfo.md)
`createdAt` | Date
`updatedAt` | Date
`pinnedAt` | Date
`content` | string

## Example

```typescript
import type { EmailMessageV2DetailResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "partType": null,
  "id": null,
  "pathPartId": null,
  "parentPathPartId": null,
  "materializedPath": null,
  "tenantId": null,
  "name": null,
  "externalMessageId": null,
  "externalSourceFolder": null,
  "sentAt": null,
  "receivedAt": null,
  "preview": null,
  "ingestionState": null,
  "title": null,
  "sender": null,
  "recipients": null,
  "ccRecipients": null,
  "bccRecipients": null,
  "attachments": null,
  "owner": null,
  "createdAt": null,
  "updatedAt": null,
  "pinnedAt": null,
  "content": null,
} satisfies EmailMessageV2DetailResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EmailMessageV2DetailResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


