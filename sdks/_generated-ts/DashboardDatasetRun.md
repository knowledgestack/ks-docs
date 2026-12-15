
# DashboardDatasetRun

How one dataset ran when an edit or a publish was checked.

## Properties

Name | Type
------------ | -------------
`datasetId` | string
`status` | [DashboardDatasetStatus](DashboardDatasetStatus.md)
`message` | string
`columns` | Array&lt;string&gt;
`rowCount` | number
`truncated` | boolean

## Example

```typescript
import type { DashboardDatasetRun } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "datasetId": null,
  "status": null,
  "message": null,
  "columns": null,
  "rowCount": null,
  "truncated": null,
} satisfies DashboardDatasetRun

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardDatasetRun
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


