
# QueryDashboardDataRequest


## Properties

Name | Type
------------ | -------------
`draft` | boolean
`versionId` | string
`filterValues` | { [key: string]: any; }
`datasetIds` | Array&lt;string&gt;

## Example

```typescript
import type { QueryDashboardDataRequest } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "draft": null,
  "versionId": null,
  "filterValues": null,
  "datasetIds": null,
} satisfies QueryDashboardDataRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as QueryDashboardDataRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


