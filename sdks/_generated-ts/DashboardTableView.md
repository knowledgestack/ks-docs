
# DashboardTableView


## Properties

Name | Type
------------ | -------------
`type` | string
`columns` | [Array&lt;DashboardTableColumn&gt;](DashboardTableColumn.md)
`sort` | [DashboardTableSort](DashboardTableSort.md)

## Example

```typescript
import type { DashboardTableView } from '@knowledge-stack/ksapi'

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "columns": null,
  "sort": null,
} satisfies DashboardTableView

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DashboardTableView
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


