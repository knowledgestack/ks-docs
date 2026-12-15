
# SearchDashboardsResponse

Ranked dashboards the caller can read.

## Properties

Name | Type
------------ | -------------
`results` | [Array&lt;DashboardSearchResult&gt;](DashboardSearchResult.md)

## Example

```typescript
import type { SearchDashboardsResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "results": null,
} satisfies SearchDashboardsResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchDashboardsResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


