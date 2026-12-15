
# DashboardMissingDataSource

A dataset whose data source no longer exists; its tiles fail for everyone.

## Properties

Name | Type
------------ | -------------
`datasetId` | string
`dataSourceId` | string

## Example

```typescript
import type { DashboardMissingDataSource } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "datasetId": null,
  "dataSourceId": null,
} satisfies DashboardMissingDataSource

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardMissingDataSource
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


