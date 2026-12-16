
# DashboardDatasetResult

One dataset\'s rows, or why there are none.  A dataset that did not run is reported here, with status other than ``ok``, and never fails the request or the other datasets.

## Properties

Name | Type
------------ | -------------
`status` | [DashboardDatasetStatus](DashboardDatasetStatus.md)
`message` | string
`columns` | Array&lt;string&gt;
`rows` | Array&lt;Array&lt;any&gt;&gt;
`truncated` | boolean

## Example

```typescript
import type { DashboardDatasetResult } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "status": null,
  "message": null,
  "columns": null,
  "rows": null,
  "truncated": null,
} satisfies DashboardDatasetResult

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardDatasetResult
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


