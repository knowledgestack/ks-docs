
# DashboardResponse

A dashboard at one published version.

## Properties

Name | Type
------------ | -------------
`id` | string
`pathPartId` | string
`name` | string
`versionId` | string
`version` | number
`spec` | [DashboardSpec](DashboardSpec.md)
`canWrite` | boolean
`draftRevision` | number

## Example

```typescript
import type { DashboardResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "pathPartId": null,
  "name": null,
  "versionId": null,
  "version": null,
  "spec": null,
  "canWrite": null,
  "draftRevision": null,
} satisfies DashboardResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


