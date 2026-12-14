
# UpdateWorkflowDefinitionRequest

Full replacement (PUT semantics).

## Properties

Name | Type
------------ | -------------
`scheduleCadence` | [ScheduleCadence](ScheduleCadence.md)
`scheduleStartAt` | Date
`scheduleTimezone` | string
`name` | string
`description` | string
`maxRunDurationSeconds` | number
`instructionPathPartId` | string
`parentPathPartId` | string
`isActive` | boolean
`approvalRequired` | boolean
`selectedSkillIds` | Array&lt;string&gt;
`commonFilePathPartIds` | Array&lt;string&gt;
`defaultPublishPathPartId` | string
`autoPublish` | boolean

## Example

```typescript
import type { UpdateWorkflowDefinitionRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "scheduleCadence": null,
  "scheduleStartAt": null,
  "scheduleTimezone": null,
  "name": null,
  "description": null,
  "maxRunDurationSeconds": null,
  "instructionPathPartId": null,
  "parentPathPartId": null,
  "isActive": null,
  "approvalRequired": null,
  "selectedSkillIds": null,
  "commonFilePathPartIds": null,
  "defaultPublishPathPartId": null,
  "autoPublish": null,
} satisfies UpdateWorkflowDefinitionRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateWorkflowDefinitionRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


