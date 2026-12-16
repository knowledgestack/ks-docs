
# DashboardDataResponse

Each requested dataset\'s outcome; some can have rows while others failed.

## Properties

Name | Type
------------ | -------------
`datasets` | [{ [key: string]: DashboardDatasetResult; }](DashboardDatasetResult.md)

## Example

```typescript
import type { DashboardDataResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "datasets": null,
} satisfies DashboardDataResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardDataResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


