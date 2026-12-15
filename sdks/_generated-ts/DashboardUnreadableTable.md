
# DashboardUnreadableTable

A table behind the dashboard that a recipient could not query.

## Properties

Name | Type
------------ | -------------
`dataSourceId` | string
`table` | string
`followsSourceFile` | boolean

## Example

```typescript
import type { DashboardUnreadableTable } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "dataSourceId": null,
  "table": null,
  "followsSourceFile": null,
} satisfies DashboardUnreadableTable

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardUnreadableTable
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


