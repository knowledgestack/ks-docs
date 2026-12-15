
# DashboardShareCheckResponse


## Properties

Name | Type
------------ | -------------
`recipients` | [Array&lt;DashboardShareRecipient&gt;](DashboardShareRecipient.md)
`missingDataSources` | [Array&lt;DashboardMissingDataSource&gt;](DashboardMissingDataSource.md)
`missingTables` | [Array&lt;DashboardMissingTable&gt;](DashboardMissingTable.md)

## Example

```typescript
import type { DashboardShareCheckResponse } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "recipients": null,
  "missingDataSources": null,
  "missingTables": null,
} satisfies DashboardShareCheckResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardShareCheckResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


