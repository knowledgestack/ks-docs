
# DashboardDataset

One saved read-only query. ``params`` lists the filters it reads.

## Properties

Name | Type
------------ | -------------
`id` | string
`dataSourceId` | string
`sql` | string
`params` | Array&lt;string&gt;
`rowLimit` | number

## Example

```typescript
import type { DashboardDataset } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "dataSourceId": null,
  "sql": null,
  "params": null,
  "rowLimit": null,
} satisfies DashboardDataset

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardDataset
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


