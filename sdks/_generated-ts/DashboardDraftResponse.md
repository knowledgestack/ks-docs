
# DashboardDraftResponse


## Properties

Name | Type
------------ | -------------
`revision` | number
`baseVersionId` | string
`spec` | [DashboardSpec](DashboardSpec.md)
`changed` | [DashboardChangedIds](DashboardChangedIds.md)
`runReport` | [Array&lt;DashboardDatasetRun&gt;](DashboardDatasetRun.md)

## Example

```typescript
import type { DashboardDraftResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "revision": null,
  "baseVersionId": null,
  "spec": null,
  "changed": null,
  "runReport": null,
} satisfies DashboardDraftResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardDraftResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


